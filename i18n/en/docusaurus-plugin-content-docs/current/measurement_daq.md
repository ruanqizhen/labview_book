# Data Acquisition

Data acquisition (DAQ) is the foundational first step of most test and measurement applications. It is responsible for digitizing and collecting signals representing physical quantities from hardware devices.

## Utilizing Device Drivers

Regardless of the DAQ hardware you use, employing a LabVIEW-specific driver dramatically simplifies development. Hardware devices for data collection are highly diverse, spanning card-based DAQ boards, benchtop instruments, and embedded smart sensors. Although their drivers vary, their operational lifecycles are identical: initializing the device, configuring its hardware settings, reading or writing data, and closing the device session to release resources.

NI-designed hardware comes with native LabVIEW drivers (such as NI-DAQmx). Most third-party hardware manufacturers also provide LabVIEW instrument drivers, which can be downloaded from their websites.

For stand-alone instruments, LabVIEW features the **Find Instrument Drivers** finder to locate, download, and install drivers from the NI Instrument Driver Network (IDNet). This tool is accessible via **Tools >> Instrumentation >> Find Instrument Drivers...**.

The figure below shows the startup screen of the tool:

![Find Instrument Drivers Tool](../../../../docs/images/image454.png)

To use this tool, log in using your ni.com credentials. You can then search for drivers by manufacturer, model name, or keywords. The figure below shows typical search results:

![Search Results](../../../../docs/images/image455.png)


## Calling C-Language Drivers in LabVIEW

Some hardware lacks native LabVIEW drivers but provides C-language API libraries instead. These are typically distributed as Dynamic Link Libraries (DLLs) on Windows (or shared libraries on other OSs) alongside a C header file (`.h`) declaring the function prototypes.

In LabVIEW, you can call these DLL functions directly using the **Call Library Function Node (CLFN)**. However, wiring CLFNs directly on your main Block Diagram is cumbersome. A much cleaner practice is to wrap the C-language driver functions into a reusable LabVIEW VI library.

You can do this easily using LabVIEW's **Import Shared Library** wizard (**Tools >> Import >> Shared Library...**), which parses the header file and automatically generates wrapper VIs for all functions in the DLL. Using wrapper VIs is far superior to using raw CLFNs because the VIs can be documented with descriptions, parameter ranges, and standard LabVIEW error terminals.

For high-use drivers, you should design a professional, unified API library rather than just exposing 1-to-1 mappings of DLL functions. A single, intuitive LabVIEW VI can invoke multiple underlying DLL functions to perform a logical operation (e.g., initializing, configuring, and checking errors in a single step). You can look at the architecture of standard IVI instrument drivers as a design reference for wrapping DLLs.

## Developing Custom Instrument Drivers

For simpler or custom-built devices that do not come with any driver software, you must communicate with them directly using low-level commands (typically ASCII strings or binary packets) sent over standard communication buses.

Instruments connect to PCs via physical buses like GPIB, USB, Serial (RS-232), or Ethernet (TCP/IP). In LabVIEW, you control these connections using the **Virtual Instrument Software Architecture (VISA)** API (located under **Programming >> Instrument I/O >> VISA**). The most common functions are **VISA Write** and **VISA Read**:

A note on which buses you will actually meet today: GPIB was the instrument bus of the last century, and most new instruments have dropped it. The mainstream interfaces on modern benchtop instruments are USB (speaking the USBTMC protocol, so the instrument appears as a VISA device rather than a virtual serial port) and Ethernet (following the LXI standard, with a built-in web configuration page; the command channel usually speaks HiSLIP, the modern VISA-over-TCP protocol, which adds message framing and interrupt handling over the older practice of sending raw SCPI strings to TCP port 5025). Fortunately the programming model barely changes: GPIB, USBTMC, or HiSLIP, you open a VISA resource, write SCPI command strings, and read responses; only the resource name format differs (for example `USB0::0x2A8D::...::INSTR` or `TCPIP0::192.168.1.100::hislip0::INSTR`). When buying new instruments, prefer LXI/USBTMC models; keep legacy GPIB instruments alive with a USB-GPIB adapter.

![VISA Functions](../../../../docs/images/image456.png)

By supplying a properly formatted **VISA Resource Name** (e.g., `GPIB0::2::INSTR` or `TCPIP0::192.168.1.100::inst0::INSTR`), VISA handles the underlying hardware protocol transport automatically.

Calling raw VISA functions directly in your application code is bad practice. Instead, you should design a custom Instrument Driver. This is a modular VI library that encapsulates command sequences into logical VIs (e.g., *Initialize.vi*, *Configure Voltage.vi*, *Read Measurement.vi*, *Close.vi*). For example, a single *Read Measurement.vi* might perform a serial sequence of: **VISA Write** (sending the query command), **VISA Read** (retrieving the ASCII response), and string formatting (parsing the text into a numeric double). The block diagram below shows a VI from the Agilent 34401 multimeter driver, which encapsulates this exact command-response pattern using VISA functions (Agilent's instrument business was spun off as Keysight in 2014, so this multimeter's successors and drivers now live under the Keysight name; the screenshot and driver VI are from the Agilent era, and the principle is unchanged):

![Driver VI Block Diagram](../../../../docs/images/image457.png)

When building an instrument driver, align its architecture with industry standards like the National Instruments Instrument Driver Guidelines. Organizing the driver VIs in a standard palette structure (Initialize, Configure, Action/Status, Data, Utility, Close) makes it immediately familiar to other LabVIEW developers, reducing their learning curve.


## Interchangeable Virtual Instrument (IVI) Drivers

The **Interchangeable Virtual Instrument (IVI)** driver standard is defined by the IVI Foundation to enable hardware interchangeability at runtime.

Traditional instrument drivers bind your software application to a specific instrument model and driver. If you swap a multimeter (e.g., replacing a Fluke 45 with an Agilent 34401A), you must rewrite and recompile the test code to use the new driver VIs. IVI solves this by decoupling the application logic from the physical hardware.

To achieve this, the IVI Foundation standardized API interfaces for common instrument classes, such as oscilloscopes, digital multimeters (DMMs), and function generators. Each category has an **IVI Class Driver** defining standard properties and functions, and an **IVI Specific Driver** written for a particular instrument model. The class driver acts as a polymorphic interface: it intercepts calls from the application and routes them to the active specific driver (e.g., the `IviDmm` class driver routing commands to the `fl45` specific driver).

![IVI Architecture](../../../../docs/images/image458.png)

The mapping between the Class Driver and the Specific Driver is configured externally in the IVI Configuration Store. You configure these logical names, driver sessions, and hardware assets using **Measurement & Automation Explorer (MAX)**, which is installed with the drivers (DAQmx, NI-VISA, and so on), not with LabVIEW itself. MAX's functionality is being migrated to the newer Hardware Configuration Utility (feature parity planned around 2027 Q2, MAX end of life planned for 2032); see the DAQmx section below. Either tool can make the settings described here.

By writing your test applications using IVI Class VIs, swapping physical hardware is as simple as updating the mapping in MAX. You do not need to edit or recompile a single line of your application code. This architecture is highly beneficial for large-scale industrial test systems or calibration software deployed across multiple labs with varying equipment configurations.


## NI-DAQmx: The Core Model for NI DAQ Hardware

The preceding sections described drivers in general. If your hardware is an NI data acquisition device (a USB DAQ device, a cDAQ chassis, PXI/PXIe modules, C Series modules in a cRIO, and so on), the driver you actually program against is NI-DAQmx. As of this revision (late 2026), the latest LabVIEW release is 2026 Q3 and the latest DAQmx release is 2026 Q4. DAQmx ships separately from LabVIEW, so after installing LabVIEW you must also install a matching DAQmx version; without it, the DAQmx palette simply does not exist. This section explains the DAQmx programming model, which the later discussions of hardware timing, producer-consumer architecture, and TDMS storage all build on.

### Tasks and Channels

DAQmx has two fundamental concepts: **channels** and **tasks**.

A physical channel is a terminal on the hardware, named by a string such as `Dev1/ai0`: `Dev1` is the device name (rename it to something meaningful in the configuration utility rather than relying on the default number, which can change on another computer), and `ai0` is analog input channel 0 on that device. Similarly, `ao0` is an analog output, `port0/line0` a digital line, and `ctr0` a counter.

A virtual channel layers measurement configuration on top of a physical channel: what is being measured (voltage, temperature, strain, frequency...), the input range, the terminal configuration (differential, RSE, NRSE), and scaling (thermocouple type, custom scales, and so on). Your program reads scaled engineering units, not raw ADC codes.

A task is a set of virtual channels plus shared timing and triggering configuration. The key point: **all channels in one task share the same sample clock and trigger**, so they are sampled in strict synchrony. Conversely, channels that need different sample rates, or different I/O types (analog input versus counters, say), must go in separate tasks. Synchronizing separate tasks relies on shared clock sources and trigger signals (the PXI backplane trigger bus, the shared clocks inside cDAQ/cRIO chassis), not on pressing "start" at the same moment in software.

In the program, a task travels along a task-handle wire, much like a file reference or a VISA resource name: create it, pass it through the configuration and read/write functions, and clear it at the end. A task wire and an error wire running left to right through the whole program is the basic skeleton of every DAQmx application.

You can also predefine global virtual channels or tasks in the configuration utility (MAX or Hardware Configuration Utility, below) and reference them by name. The trade-off is practical: utility-defined tasks can be tweaked without editing or recompiling code, which is handy during bring-up, but the configuration then lives outside your program, is easy to forget when deploying to another computer, and is invisible to version control. My habit is to create tasks in code in any program that matters, exposing range, sample rate, and similar settings as front-panel controls or configuration-file parameters, and to use the utility only to verify wiring and signals (its test panels show live waveforms).

### The Standard Flow: Create Channel, Timing, Trigger, Start, Read/Write, Stop, Clear

A complete DAQmx program almost always wires the same sequence of nodes (all on the **Measurement I/O >> NI-DAQmx** palette):

1. **DAQmx Create Virtual Channel** — specify the physical channels (`Dev1/ai0:3` means ai0 through ai3), measurement type, range, and terminal configuration. Call it repeatedly to add channels with different settings to the same task, or use a range string when the settings are identical.
2. **DAQmx Timing** — set the sample clock: sample rate (samples per second per channel), acquisition mode (finite or continuous, below), and samples per channel.
3. **DAQmx Trigger** (optional) — a start trigger or reference trigger, for example "begin when ai0 rises through 2.5 V" or "keep this many pretrigger samples." Skip it and acquisition begins as soon as the task starts.
4. **DAQmx Start Task** — move the task from configured to running. Starting explicitly keeps the start moment under your control; without it, the first Read/Write starts the task implicitly, which is fine for throwaway programs. For multi-task synchronization, start the slave tasks first and the master (trigger source) last.
5. **DAQmx Read / DAQmx Write** — loop over these. Read is polymorphic; its instances are named by channel count, sample count, and data type, such as "Analog 1D DBL NChan NSamp" or "Analog Waveform NChan NSamp." The waveform instances give you t0 and dt for free, which graphing and analysis both appreciate. Output tasks use DAQmx Write to push waveforms or arrays into the output buffer.
6. **DAQmx Stop Task + DAQmx Clear Task** — stop, then clear to release the hardware. Clear must execute on every path, including error paths: put it after the loop with the error wire running through, or the device stays reserved by the dead task and the next run fails with a "resource reserved" style error until you restart the program or replug the device. A stopped-but-not-cleared task can be restarted to avoid reconfiguring, but always clear before the program exits.

For parameters the functions do not expose, use the DAQmx property nodes (DAQmx Channel, DAQmx Timing, DAQmx Read, and so on) — for example, reading Available Samples Per Channel to see how much data is buffered, or adjusting the read timeout. Think of the property nodes as the driver's advanced settings page.

A minimal finite acquisition: four differential voltage channels, ±10 V range, 100 kS/s, 10,000 samples per channel (0.1 s of data). Create Virtual Channel gets `Dev1/ai0:3`; Timing is set to Finite Samples, rate 100000, samples per channel 10000; after Start, a single Read of 10,000 samples waits until the frame is complete (give it a timeout comfortably longer than 0.1 s); then Stop and Clear. No loop needed. This is oscilloscope-style "trigger one frame, look at one frame" acquisition.

### Finite vs. Continuous Acquisition, and Buffer Overflows

The two acquisition modes differ in more than how much data you get; they change how buffering works:

| | Finite Samples | Continuous Samples |
|---|---|---|
| Stopping | Hardware stops after the requested samples per channel | Runs until your program stops it |
| Buffer size | Determined by samples per channel; holds the whole frame | Allocated by DAQmx based on the sample rate (or set with DAQmx Configure Input Buffer) |
| Read rhythm | Read once, after the frame completes | Read in a loop, one chunk at a time, keeping up with the acquisition |
| Typical use | Triggered frame capture, sweeps, one-shot measurements | Long-term monitoring, streaming to disk, closed-loop control |

To understand overflow errors, separate the two buffer stages: the onboard FIFO (small, filled by the hardware clock) and the driver buffer in PC memory (large, drained by Read). Data flows hardware FIFO, then driver buffer, then your program. If either stage fills faster than it drains, it overflows:

- **Onboard FIFO overflow** (commonly error -200361): data cannot move from the device to the PC as fast as it is sampled — sample rate too high, USB bandwidth exhausted, or the PC too busy. Lower the rate, reduce the channel count, or move to a faster bus (PXIe, Ethernet chassis).
- **Driver buffer overwritten** (commonly error -200279): your program reads too slowly, unread samples are overwritten by new ones, and Read discovers the samples it asked for no longer exist. This is the most common overflow, usually because the reading loop also does slow work (saving to disk, heavy analysis, redrawing a large graph). The cure is the producer-consumer architecture of the next chapter: the acquisition loop only reads and enqueues blocks; processing and saving live in other loops.

For continuous acquisition, a useful rule of thumb is to read roughly 0.05 to 0.2 seconds of data per Read. Tiny reads (one sample at a time) waste CPU on call overhead; huge reads add display and processing latency. At 100 kS/s, reading 10,000 samples (0.1 s) per iteration is typical. The Read timeout must exceed the time needed to accumulate one chunk or you will get spurious timeout errors. A timeout of -1 waits forever, which is convenient while debugging but makes the Stop button useless in a finished program (the loop is stuck inside Read); use a finite timeout and check your stop condition when it expires.

One more trap: if processing genuinely cannot keep up with a continuous acquisition, choose a policy explicitly rather than letting it error out — lower the sample rate, or deliberately keep only the newest data (configurable through DAQmx Read properties such as Overwrite Mode). But discarding data must be visible in the user interface, never silent. Losing test data without knowing is far worse than a program that stops with an error.

### Practicing Without Hardware: Simulated Devices

With no DAQ device at hand, create a **simulated device** in the configuration utility: when adding a device in MAX or Hardware Configuration Utility, choose to simulate an NI-DAQmx device and pick a model (a USB DAQ device, or a cDAQ chassis with modules). It appears in the device list like real hardware, gets its own device name, and your DAQmx code can create tasks and read from it normally; the analog input data is a driver-generated signal, typically a sine wave with noise.

Simulated devices are ideal for writing the program structure and UI before hardware arrives, for demos, and as stand-ins in automated tests. Know their limits, though: real timing behavior, trigger accuracy, channel crosstalk, and range errors are not simulated, and some device models cannot be simulated at all. Running correctly against a simulated device proves your program logic, not your signal chain — a wrong range or terminal configuration will not be caught this way.

### MAX and Hardware Configuration Utility

MAX (Measurement & Automation Explorer) is NI's traditional hardware configuration tool: check that devices are recognized, rename them, run self-tests, open test panels, create global channels and tasks, and configure IVI and VISA resources. Note that MAX is **installed with the drivers** (DAQmx, NI-VISA, and so on), not with LabVIEW itself. Installing only LabVIEW and finding no devices in MAX is the most common beginner version of "why can't it see my DAQ card?"

NI is migrating MAX's functionality to the newer Hardware Configuration Utility. Per NI's published plan, the two reach feature parity around 2027 Q2, and MAX is scheduled for end of life in 2032. For now both tools may coexist on one machine and edit the same configuration; on a fresh system, prefer Hardware Configuration Utility, but MAX remains usable through the migration. Wherever this book says "configure it in MAX," either tool will do.

### No-Code Modern Entry Points: FlexLogger and InstrumentStudio

Not every measurement deserves a LabVIEW program. NI offers two interactive, no-programming entry points worth knowing:

- **FlexLogger** is configuration-based data-logging software: pick channels, set sample rates and logging conditions, and record to TDMS. Its Lite edition is free and covers basic channel configuration and logging; triggers, alarms, and calculated channels are in the paid editions. It suits bench experiments where the priority is getting data recorded now rather than building a half-finished VI for a one-off test.
- **InstrumentStudio** provides interactive soft front panels for PXI/PXIe instrument modules — oscilloscopes, DMMs, function generators — so you can adjust settings and view waveforms by hand. Use it to confirm the signal and instrument setup are right, then reproduce that configuration in LabVIEW. It ships with the relevant instrument drivers.

Both are front ends to LabVIEW, not replacements: as soon as you need an automated sequence, conditional logic, or coordination with other equipment, you are back to writing a program. Conversely, anything these tools can confirm in five minutes should not cost you half a day of trial code.

### Choosing Between cDAQ, PXIe, and cRIO

All three platforms are current products with new models still appearing. The choice turns mainly on determinism requirements and cost level (qualitative, for a chassis plus modules):

| Platform | Form | Determinism | Cost level | Fits |
|---|---|---|---|---|
| USB DAQ device | Single device on USB | None; Windows software timing | Low | Teaching, few channels, low-speed monitoring |
| cDAQ | Chassis + C Series modules, attached to a PC (USB/Ethernet) | None (hardware-timed sampling in the chassis, but the program runs on Windows) | Medium | Many channels of mixed signal types (thermocouples, strain, vibration) on the bench |
| PXIe | Chassis + modules, Windows or RT controller | Deterministic with an RT controller; strongest backplane clock/trigger synchronization | High | High-speed automated test systems synchronizing many instruments |
| cRIO | Chassis + C Series modules, NI Linux RT controller, optional FPGA | High: deterministic RT loops, nanosecond-scale logic in FPGA | Medium-high | Standalone operation without a PC, closed-loop control, harsh environments, long deployments |

A simple decision order: if you only need signals recorded into a PC, cDAQ or a USB device suffices; if many instruments must stay tightly synchronized at high rates, choose PXIe; if the program must run on its own without depending on Windows staying alive, or must close a fast control loop, choose cRIO. Note that cDAQ and cRIO share the same C Series modules — the difference is whether the chassis contains a controller that runs your program independently — so channel configurations validated on cDAQ largely carry over to cRIO.

One clarification: determinism means predictable program response time, not more accurate sampling. Sample instants are set by the hardware clock and are good on all three platforms when hardware-timed; what Windows cannot promise is when your program reads data, makes a decision, and drives an output. If a requirement says "cut the output within X ms of an over-limit signal," do not rely on Windows — use RT or FPGA.

## Software vs. Hardware Timing

Many LabVIEW applications require specific tasks to execute at timed intervals. The level of precision required varies significantly depending on the application.

For simple UI updates or control loops, timing constraints are relatively relaxed. Consider this program:

![](../../../../docs/images/image43.png)

It performs calculations and refreshes the user interface roughly every 200 milliseconds. A timing deviation of $\pm$20 ms does not affect its usability or accuracy.

Conversely, high-speed data acquisition demands extreme timing precision. If you are sampling a physical waveform, the time interval between individual data points must be highly stable (often requiring sub-nanosecond jitter) to prevent signal distortion.

### Basic Timing Functions

For general software timing, LabVIEW provides several primitives in the **Programming >> Timing** palette, including **Tick Count (ms)**, **Wait (ms)**, **Wait Until Next ms Multiple**, **Time Delay**, and **Elapsed Time**.

To measure execution time, you can query **Tick Count (ms)** before and after a block of code, as shown below:

![Using Flat Sequence Structure](../../../../docs/images/image167.png)

The **Elapsed Time** Express VI provides similar timing measurements but includes built-in output flags for elapsed time thresholds.

For simple delays, you can use the **Wait (ms)** or **Time Delay** functions. In desktop operating systems like Windows, these functions have a resolution limit of 1 to 2 milliseconds, and their execution accuracy can deviate by several milliseconds depending on CPU load. **Wait Until Next ms Multiple** provides slightly higher precision because it aligns execution to the system clock grid.

For basic UI loops, **Wait (ms)** is perfectly sufficient. For low-speed software-timed data acquisition, **Wait Until Next ms Multiple** is a better choice. However, if your application requires high-precision or deterministic timing, you must look to advanced techniques.

### Wait vs. Wait Until Next ms Multiple

In loop-based software execution, the two most common timing functions are **Wait (ms)** and **Wait Until Next ms Multiple**.

![Wait Function](../../../../docs/images/image234.png)

- **Wait (ms)**: Pauses execution for the specified $n$ milliseconds. The delay begins when the execution path hits the function.
- **Wait Until Next ms Multiple**: Pauses execution until the system millisecond clock becomes an integer multiple of $n$.

Let's compare these functions inside a While Loop. In the figure below, suppose the combined execution time of the **Read Data** and **Write Data** functions is $m$ milliseconds. If $m < 50$ ms, and the target loop time is 100 ms:

![Timing Functions Inside a Loop](../../../../docs/images/image235.png)

#### Cumulative Error (Jitter)

The **Wait (ms)** function starts its delay *after* the other VIs in the loop finish executing. The total time for one iteration is therefore $m + 100$ ms. Because $m$ varies slightly between iterations depending on operating system scheduling, this variation causes loop-time jitter. Furthermore, these errors accumulate over time, making it impossible to maintain a stable long-term loop frequency.

Conversely, **Wait Until Next ms Multiple** aligns execution with absolute system clock intervals (e.g., waking up at exactly 100 ms, 200 ms, 300 ms, etc.). Even if $m$ fluctuates, the function adjusts the sleep duration dynamically to hit the next multiple. Jitter is limited to the OS scheduling variation of a single iteration (typically $\pm$1–5 ms under Windows), and the error does not accumulate over time.

![Cumulative Errors of Two Timing Functions](../../../../docs/images/image236.png)


#### Timing the First Iteration

The two functions behave differently on the very first loop iteration. What will be the value of $x - y$ (measuring the total loop execution time) in the programs below?

![image](../../../../docs/images/image237.png "Function Program Runtime")

- For the **Wait (ms)** loop, the result is consistently 500 ms because each iteration runs for a flat 100 ms.
- For the **Wait Until Next ms Multiple** loop, the result is non-deterministic, ranging between $400 + m$ and $500$ ms. This occurs because the function does not align with the program's start time; it aligns with the system clock. The first iteration's wake-up can occur anywhere from 0 to 100 ms after the loop starts.

If your loop requires a precise delay on the very first iteration, you can run an initial empty **Wait Until Next ms Multiple** to align with the clock grid before entering the main processing loop:

![image](../../../../docs/images/image238.png "Function Start Time")

#### Parallel vs. Serial Wiring

In the loops above, the timing functions run in parallel with the data tasks. This allows the delay to dictate the loop time. However, if you wire the timing function in series (using sequence structures or error wires) to enforce a specific execution order:

![Serial Usage](../../../../docs/images/image239.png)

- For **Wait (ms)**, serial wiring forces the total loop duration to become $2m + 100$ ms. Any change in the execution time of the read/write VIs directly increases the loop period.
- For **Wait Until Next ms Multiple**, the loop duration remains exactly 100 ms (provided that $2m < 100$ ms), because the function dynamically adjusts its sleep time to meet the absolute wake-up grid.


### Timing with Event Structure Timeouts

An **Event Structure** can act as a loop timer via its Timeout terminal (the hourglass node in the upper-left corner). Wiring a millisecond value (e.g., `30`) triggers the **Timeout** event case at that interval if no other events occur.

Timing via Event Structure timeouts has similar precision to the **Wait (ms)** function. If your application already uses an Event Structure for UI interaction, adding a timeout case is a clean, low-overhead way to handle periodic tasks (such as updating an animation frame or refreshing a sensor readout):

![Timing with Timeout Event](../../../../docs/images/image240.png)


### Timed Loops

The timing methods discussed above run on desktop operating systems (like standard Windows) and suffer from low precision and jitter due to OS task scheduling. For deterministic software timing on real-time targets (NI CompactRIO, or PXI with an RT controller), you should use **Timed Loops**.

A **Timed Loop** (located under **Programming >> Structures >> Timed Structure**) runs at a configurable priority and aligns with specific timing sources (such as the system real-time clock or hardware scan clocks).

Let me clear up a common misunderstanding here, because the anecdote is often told in a misleading way. In a test program I worked on years ago, the accumulated timing error reached several minutes after an hour of running; switching to **Wait Until Next ms Multiple** shrank it dramatically, and a Timed Loop, which we also tried, performed about the same as Wait Until Next ms Multiple. The explanation, in hindsight, is not mysterious: the program ran on Windows, and most of the error came from **Wait (ms)** being relative timing, so each iteration's scheduling error accumulated. Anchoring wake-ups to the system clock removed the accumulation — that had nothing to do with using a Timed Loop. On Windows, a Timed Loop is **not** more accurate than Wait Until Next ms Multiple: both are bounded by the same millisecond-scale OS scheduling jitter, and neither is deterministic. What a Timed Loop adds on Windows is management conveniences — thread priority, processor affinity, phase alignment of several periodic tasks, and dynamically adjustable periods. Its irreplaceable role is on Real-Time OS targets, where it delivers microsecond-level deterministic timing that ordinary loops cannot.


### Hardware Timing

For high-speed measurements (e.g., reading 1,000 to 1,000,000 samples per second), software timing is completely unviable. Software loops cannot resolve sub-millisecond intervals on standard Windows, and software jitter would distort the captured waveform.

Instead, professional DAQ applications use **Hardware Timing**. DAQ boards have high-precision onboard crystal oscillators (hardware clocks) that trigger analog-to-digital conversions. The device driver automatically stores these samples in a hardware FIFO buffer, which is periodically read in batches by the host application.

Consider a continuous audio capture example. Using a Sound Capture Express VI is unsuitable here because it is designed only for single, one-off recordings. For continuous streaming, we use the low-level API VIs located under **Programming >> Graphics & Sound >> Sound >> Input**.

The diagram below shows a continuous audio capture program. First, **Configure Sound Input** sets the hardware clock to a sampling rate of 22,050 Hz. We configure it to read 5,000 samples per iteration. The sound card's onboard hardware clock handles the high-precision sampling, filling a buffer. When 5,000 points are collected, the driver transfers them to PC memory in a single batch, and the While Loop displays the waveform:

![Continuous Audio Capture](../../../../docs/images/image459.png)

Be clear about what the sound card is doing in this example: it is a cheap teaching prop for the "hardware timing plus buffered batch reads" pattern. LabVIEW's Sound VIs are a legacy interface — a DirectX-generation audio path on Windows and OSS on Linux, both many years old. They do not support studio-grade ASIO drivers, and they cannot bypass the mixing and resampling of the modern Windows audio stack (WASAPI shared mode): the sample rate you request may be resampled by the system, latency is uncontrolled, and channel counts and sample rates are limited. That is fine for qualitative demos with speech or ambient sound. For any measurement where the sample rate must be trustworthy, latency deterministic, or amplitude calibrated, use a DAQmx-driven acquisition device instead of making do with a sound card.

Reading and displaying data in batches is highly CPU-efficient and ensures that no samples are lost, achieving gapless, high-precision signal acquisition.