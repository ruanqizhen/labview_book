# Data Acquisition, Processing, and Display

## Structuring Your Program

When analyzing an existing application or designing a new one, it is best practice to use a top-down design methodology. Moving from a high-level architectural view down to low-level implementation details prevents getting bogged down in minutiae too early.

During the design phase, developers partition the application into vertical layers. At the highest level, they divide the application into distinct subsystems based on their general roles and interfaces. They then break down each subsystem into modular components and individual VIs. This layered approach is repeated until the individual functions are defined.

The number of hierarchical layers depends on the project's scale. A simple tool might exist as a single VI. A moderate application typically has two layers: a main VI (mediating user interaction) and several SubVIs (performing specific calculations). Complex industrial systems can span four or more layers.

While you can visualize simple projects using LabVIEW's built-in **VI Hierarchy** window (see [Using SubVIs](ramp_up_complex_vis#utilizing-sub-vis)), this tool is overwhelming for large applications. In a large project, the hierarchy diagram is a dense web of hundreds of nodes, making it impossible to analyze visually:

![A Complex Program's VI Hierarchy Diagram](../../../../docs/images/image443.png)

A standard architectural pattern for test and measurement systems splits the software into three distinct layers:

- **Presentation / User Interface Layer (Top)**: The main VI, which presents the Front Panel, handles user input events, and displays test results.
- **Business Logic / Functional Layer (Middle)**: Implements core algorithms, routing, and processing tasks. In measurement systems, this is represented by the four primary pillars: Data Acquisition, Data Processing, Data Visualization, and Data Storage.
- **Hardware Abstraction / Driver Layer (Bottom)**: Provides low-level drivers to communicate with hardware instruments (e.g., NI-DAQmx, VISA), file I/O APIs (e.g., TDMS, CSV), database connectors, and core mathematical utilities. Since LabVIEW includes these drivers out of the box, we will not focus heavily on their low-level implementation details.

The main VI employs various program structures when invoking several functional modules, adapted to the program's specific needs. Below, we introduce several structural models frequently employed in test programs.


## The Standard Loop Model

The baseline process of a measurement system runs through four sequential steps: acquisition $\rightarrow$ processing $\rightarrow$ display $\rightarrow$ storage. The simplest program structure is shown below:

![Simple Test Program Model](../../../../docs/images/image444.png)

To monitor a system continuously, you must repeat this sequence in a loop. This **Single-Loop** architecture is shown below:

![Sequential Test Program Model](../../../../docs/images/image445.png)

The loop terminates when a stop condition is met. Because this single-loop model executes sequentially, it is easy to program, debug, and understand.

However, the sequential dependency between stages is a major performance bottleneck. Because all tasks execute in a single thread, a delay in one stage stalls the entire loop. For example, writing data to disk (Data Storage) is a slow operation. The loop must wait for the disk write to finish before it can acquire the next batch of data (Data Acquisition), leading to potential buffer overflows on the DAQ card and a reduced sampling rate.


## The Pipeline Model

We can optimize performance by running these tasks in parallel, similar to a manufacturing assembly line. In a **Pipeline** architecture, while the acquisition stage collects block $N$ of data, the processing stage analyzes block $N-1$, and the display/storage stage writes block $N-2$ to disk:

![Pipeline Processing Data](../../../../docs/images/image446.png)

This pipeline model improves throughput. The overall loop execution period is no longer the *sum* of all stages, but is dictated by the *slowest single stage* in the pipeline.

However, in real-world environments, execution times fluctuate (e.g., disk writes can experience brief OS delays, or processing times vary with CPU load). If the consumer stage experiences a spike in latency, it stalls the upstream stages. To absorb these fluctuations, you should introduce a **Buffer** between stages. When acquisition runs faster than processing, data is safely buffered; when processing catches up, it drains the buffer.


## The Producer-Consumer Model

Implementing this buffer model in LabVIEW leads to the **Producer-Consumer** architecture:

In this design, a **FIFO Queue** acts as the buffer. The acquisition loop (the **Producer**) writes newly acquired data blocks directly to the queue. Enqueueing is extremely fast, ensuring that the hardware interface loop never stalls or misses a sample. A separate execution loop (the **Consumer**) continuously dequeues and processes the data:

![Data Collection and Processing Program with Buffer](../../../../docs/images/image447.png)

This Producer-Consumer pattern decouples the timing of the acquisition thread from the processing/storage threads. You can find pre-built templates for this architecture in LabVIEW's **New...** project dialog box. 

Although the Producer-Consumer pattern introduces multi-threaded complexity and requires managing queue lifecycles, it is the industry-standard architecture for high-performance test and measurement systems.

### Bound the Queue: Backpressure and Overflow Policy

The queue above is unbounded by default (no maximum size given to Obtain Queue). An unbounded queue hides a danger: if the consumer is persistently slower than the producer — the disk filled up, the analysis algorithm slows down under some condition — the queue grows without limit, piling data into memory. The program looks alive until memory runs out, or until shutdown reveals minutes of unsaved data still sitting in the queue. An unbounded queue turns "processing cannot keep up," a problem that should surface immediately, into a harder failure later.

In a finished program, give the queue a maximum size (the max queue size input of Obtain Queue), sized by how many seconds of backlog you are willing to tolerate: with 0.1-second blocks and a 5-second tolerance, the limit is 50. Once the queue is bounded, you must decide in advance what the producer does when it is full. That is the overflow policy, and there are three common choices:

- **Block and wait (backpressure)**: Enqueue Element waits for space. The acquisition loop slows down and may eventually trip a DAQmx buffer-overflow error — but that error is honest; the system truly cannot keep up. Choose this when no data may be lost and stopping with an alarm is acceptable. Set a finite enqueue timeout and check the error rather than waiting forever with a frozen UI.
- **Drop the oldest**: when full, dequeue and discard the oldest block, then enqueue. Keeps the freshest data; suits real-time monitoring and display, where old data has no value. Count the drops and show the count.
- **Drop the newest (refuse the enqueue)**: when full, discard the incoming block. Suits sampled logging; likewise, count and display the drops.

Which policy fits depends on the data, but one principle does not change: **data loss must be observable**. Silently dropped test data is far more dangerous than a program that stops with an error, because it produces results that look complete but are missing a piece. The current queue depth (# elements in queue from Get Queue Status) is also worth showing in the UI or logging — it is the most direct gauge of whether the system is keeping up, and a depth that stays high is the signal that the processing stage needs work.

### Where Channel Wires Fit

LabVIEW offers a second mechanism for passing data between loops: Channel Wires (available since LabVIEW 2016). On the diagram they look like thick lines with arrowheads connecting a writer endpoint directly to a reader endpoint; underneath they are queue-like buffers, but they remove the Obtain Queue / Enqueue / Dequeue / Release Queue boilerplate, and the data flow is visible at a glance. Common channel types include Stream (queue-like), Messenger (message-like), and Tag (latest value, overwritten).

A practical positioning: for simple one-producer/one-consumer programs, Channel Wires are cleaner to write; when you need fine control — checking depth, flushing, overflow policies, multiple consumers, passing the queue reference into subVIs or classes — the classic queue is more flexible, and the surrounding ecosystem and frameworks (DQMH, Actor Framework) are built on queues and messages. This book's examples use queues because the concepts transfer to other languages and frameworks. When you meet Channel Wires, recognize that they solve the same problem; standardizing on one style within a team matters more than the choice itself.

### Graceful Shutdown and Error Propagation

In producer-consumer programs, shutdown is where things most often go wrong. With two loops running in parallel, pressing Stop must guarantee: the acquisition loop stops and clears its DAQmx task; data already queued gets processed (or is explicitly discarded with notice); files are closed properly; every loop exits and the program does not hang. The standard approach makes stopping a **stop message**: the queue carries not bare data blocks but a cluster (or class) containing a message-type enum (Data / Stop / Configuration change...) plus the payload. When acquisition ends, the producer enqueues a stop message; the consumer processes everything ahead of it, then on receiving Stop does its cleanup (closing files) and exits. This guarantees first-in data is finished first, with no extra synchronization.

Practical points:

- Give Dequeue Element a timeout (100-500 ms) instead of waiting forever. In the timeout case, check the stop flag and error state, so that even if the producer dies abnormally and the stop message never arrives, the consumer can exit on its own rather than hang. The same applies to Event Structures: the timeout case is your chance to check exit conditions.
- Signal loops from the Stop button through an Event Structure or user events, not by polling a local variable — polling wastes CPU and can miss state changes.
- Release the queue reference only after all loops have exited. Releasing early makes a loop still waiting in Dequeue error out; the program "stops," but real errors are masked and data may be lost.

Error handling needs the same deliberate design; do not let each loop pop its own error dialog. Carry the error cluster inside the queue message (an error field in the message cluster), or funnel errors from all loops to the main loop through a dedicated error queue or user event, where they are handled centrally: log them, update the UI state, decide whether to shut down. Three principles: an error must never be swallowed — someone must learn about it; dialogs appear only in the main loop, and only once — a program whose acquisition loop pops a dialog every 0.1 seconds is unusable; and the response to an error is defined in advance (stop acquiring, preserve the data, close the files), not left to an operator clicking Continue. This matters most for acquisition: on a hardware error such as buffer overflow, the right move is usually to stop, save what was acquired, and report clearly, rather than run on and produce data nobody can trust.
