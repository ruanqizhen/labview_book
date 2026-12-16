# State Machine

## Loop with Embedded Case Structure

The loop with an embedded Case Structure is a composite pattern that nests a Case Structure inside a loop (either a For Loop or a While Loop). This is one of the most frequently used patterns in LabVIEW programming.

Suppose you need to develop a test program that executes several test tasks sequentially, such as Task A, Task B, and Task C. The standard sequential approach would look like this:

![Sequential Execution of Test Tasks](../../../../docs/images/image257.png "Sequential Execution of Test Tasks")

However, if requirements change, a rigid sequential structure lacks the flexibility to adapt. For instance, different products may require different test sequences: Product 1 might need tasks A, B, and C, while Product 2 requires C, B, and A. Writing and maintaining a separate test VI for every product variation quickly becomes a maintenance nightmare.

A much better approach is to pass the desired test sequence dynamically into a loop with an embedded Case Structure:

![Executing Test Tasks in Specified Order](../../../../docs/images/image258.png "Executing Test Tasks in Specified Order")

In a real application, the "Task Queue" would typically be a front panel input control, allowing users to select or import a sequence of tasks dynamically without modifying the code. In this simple illustration, it is represented as a block diagram array constant. The array contains the names of the tasks in their execution order. During each loop iteration, the program extracts one task name from the array, and the Case Structure selects and executes the corresponding case branch.

## Single-State Transition

If your program's logic is more complex—for example, if the next task to run depends on the outcome of the current task—you cannot predetermine the task list. Instead, the next step must be decided dynamically at runtime. You can implement this behavior using the following pattern:

![State Machine Pattern in Testing Program](../../../../docs/images/image259.png "State Machine Pattern in Testing Program")

The program starts with a default initial task. After the code inside the Case Structure executes, it evaluates the results and determines the next task. A While Loop is used because the total number of iterations is unknown at compile time. A shift register passes the next state to the loop's next iteration. Additionally, the Case Structure includes an "End Test" case that passes a `True` value to the loop's conditional terminal to stop execution.

This architecture is called a **State Machine**. A state machine consists of a set of discrete states. The program exists in exactly one state at a time and transitions to another state in response to inputs or conditions. In LabVIEW, each case branch of the Case Structure represents a state, and each iteration of the While Loop represents a state execution and transition.

Because state machines are so common, LabVIEW provides a built-in template. You can access it from the LabVIEW startup screen:

![State Machine Template](../../../../docs/images_2/z151.png "State Machine Template")

Alternatively, you can create it via **File -> New... -> VI -> From Template -> Frameworks -> Design Patterns -> Standard State Machine**:

![State Machine Template in New VI Templates](../../../../docs/images/image260.png "State Machine Template in New VI Templates")

Using this template ensures a standard, readable structure for managing complex, state-dependent logic.

## Multi-State Transitions

In a standard state machine, each state can only determine its immediate successor. However, complex applications may require scheduling multiple future states. This can be achieved by using a queue to hold pending states.

A queue is a First-In, First-Out (FIFO) data structure. In LabVIEW, Queue VIs are located under **Programming -> Synchronization -> Queue Operations**. Although LabVIEW queues are primarily designed for inter-thread communication (as discussed in the [Pass by Reference](pattern_pass_by_ref#queues) section), they can also be used as a state buffer to store and sequence upcoming states.

The figure below shows a queue-based state machine (often called a **Queued State Machine** or QSM, which is a precursor to the standard **Queued Message Handler** pattern):

![State Machine with Queue Implementation](../../../../docs/images/image261.png "State Machine with Queue Implementation")

The process begins by creating a queue to hold the states. The initial state is enqueued before entering the loop. In each loop iteration, the next state is dequeued and fed into the Case Structure's selector terminal. At the end of a state execution, the code can enqueue multiple future states, allowing the program to schedule complex multi-step sequences dynamically.

## Effective Use of State Machines

State machines are an excellent way to design and document program execution. A common LabVIEW development workflow is to design a state transition diagram on paper or a whiteboard first, and then translate it directly into LabVIEW code.

However, state machines have two primary limitations:
1. **Readability**: Because a Case Structure (like Event Structures and Stacked Sequence Structures) can only display one case branch at a time on the block diagram, it is difficult to read the entire program's flow at a glance.
2. **Complexity and Scalability**: When an application grows to dozens or hundreds of states, the state diagram becomes spaghetti-like, and a Case Structure with too many branches becomes difficult to maintain. For large applications, you should modularize your states into hierarchical levels. For example, a main manufacturing VI might have high-level states like *Design*, *Production*, and *Testing*. The *Testing* state can then call a SubVI that runs a child state machine with sub-states like *Test Keyboard* and *Test Screen*.

Historically, before LabVIEW introduced Event Structures, state machines were used to poll user interface controls. Today, Event Structures have completely replaced polling state machines for UI programming. The **Event Loop** pattern (discussed in the [Event Structure](pattern_ui) section) is itself a type of state machine, but using Event Structures is much more efficient for UI events.

In computer science, state machines (like Finite State Automata) are widely used for lexical analysis, parsing, and compiler design. In the following section, we will build a parser for arithmetic expressions using a state machine to demonstrate these principles.

### Program Requirements

We will develop a program that evaluates arithmetic expressions presented as a string. To keep the example manageable, we assume the following constraints:
- The input string contains only digits (0-9) and the four basic arithmetic operators (`+`, `-`, `*`, `/`) with no spaces. Any other characters will trigger an error.
- All numbers in the input are positive integers (though division can yield real numbers).
- Multiplication and division have higher precedence than addition and subtraction.
- String parsing must be done character-by-character without advanced search functions.

For example, the input `"1+2*3-4/5-6"` should evaluate to `0.2`.

### Designing the Data Structure

We cannot evaluate the string strictly from left to right because multiplication and division take precedence over addition and subtraction. When we encounter an addition or subtraction operator, we must temporarily store it and its operand until we determine if a higher-precedence operator follows.

For simple precedence rules, this could be handled using shift registers. However, to support general expressions (including parentheses), we need a **Stack** data structure. A stack is a Last-In, First-Out (LIFO) data structure, similar to a physical stack of plates or a bullet magazine: you push elements onto the top and pop them from the top.

![Bullet Magazine](../../../../docs/images_2/z153.png "Bullet Magazine")

Although LabVIEW does not have a native Stack data type, a stack is easy to build. One way uses a queue: **Enqueue Element at Opposite End** inserts an element at the front of the queue, so pushing with that function and popping with the ordinary **Dequeue Element** (which also takes from the front) gives last-in, first-out behavior. Note that there is no "Dequeue Element at Opposite End" function — do not go looking for it. An even more straightforward approach is an array in a shift register: push by appending to the end of the array, pop by taking and deleting the last element.

We will use two stacks: a data stack for operands/results, and an operator stack for operators. The input string itself will be stored in a character queue for sequential reading.

As the program reads characters, it pushes operands and operators onto their stacks. It then evaluates precedence to decide when to pop operands and perform calculations.

### Designing the State Diagram

We can decompose the parsing process into six distinct states:
- **Init**: Checks the next character. If it is a digit, transitions to *Construct Number*. If the queue is empty, transitions to *Calculate*.
- **Construct Number**: Combines consecutive digit characters into a single integer. If the next character is still a digit, remains in this state. If the queue is empty, transitions to *Calculate*. If it is `+` or `-`, transitions to *Check Stack 1*. If it is `*` or `/`, transitions to *Check Stack 2*.
- **Check Stack 1**: Evaluates the operator at the top of the operator stack. If the stack is empty, transitions to *Push*. Otherwise, transitions to *Calculate*.
- **Check Stack 2**: Evaluates the operator at the top of the operator stack. If the stack is empty or contains `+` or `-` (which have lower precedence), transitions to *Push*. If it contains `*` or `/` (same precedence), transitions to *Calculate*.
- **Push**: Pushes the parsed number and current operator onto their respective stacks, then transitions back to *Init*.
- **Calculate**: Pops an operator and two operands, performs the calculation, and pushes the result back onto the data stack. It then determines the next state based on the next operator. If the operator stack is empty, the program terminates.

The state diagram is illustrated below:

![State Diagram](../../../../docs/images_2/z150.png "State Diagram")

### Programming the Application

First, we create a Type-defined Enumeration (typedef enum) control listing all our state names. Using a typedef ensures that any changes to the state list will propagate automatically throughout the application.

![State Control](../../../../docs/images_2/z154.png "State Control")

The application uses a standard single-state transition state machine structure, with a While Loop, a Case Structure, and initialization/cleanup code:

![Main Program](../../../../docs/images_2/z155.png "Main Program")

- The sub-loop in the bottom left converts the input string into a character queue.
- The two wires passing through the While Loop's shift registers represent the data stack (top) and operator stack (bottom).
- Each case branch processes its data and outputs the next state.

The image above shows the **Init** state. When it detects a digit, it transitions to **Construct Number** and pushes an initial `0` onto the data stack to initialize the number construction process.

> [!NOTE]
> In older LabVIEW versions, using the range `"0".."9"` in a Case Structure's string selector label does not match the character `"9"` due to ASCII sorting bugs. You must explicitly write `"0".."9", "9"` to handle this case. See [Case Structure with String Inputs](structure_cond_seq#other-data-types) for details.

The **Construct Number** state retrieves the working value from the data stack, multiplies it by 10, adds the new digit value, and pushes the updated value back:

![Constructing Number Data](../../../../docs/images_2/z156.png "Constructing Number Data")

The **Calculate** state pops the operator and the top two operands from the data stack, performs the calculation (e.g., addition in the case below), pushes the result back, and checks the next character to determine the next state:

![Calculating](../../../../docs/images_2/z157.png "Calculating")

## Choosing a Framework: From State Machines to DQMH and the Actor Framework

The earlier sections cover how to organize states inside a single loop. As a program grows, the question changes: how do multiple loops and modules communicate, who starts and stops whom, and where do errors go? At that point you are choosing a framework, not a state machine style. The options below run from smallest to largest; each builds on the concepts of the previous one, so there is no need to jump straight to the top.

1. **Enum state machine**: one While Loop plus a Case Structure, with the state carried in an enum shift register. Good for single-task programs with a fixed flow, such as a sequential instrument test or a file-processing utility. There is no inter-loop communication, and debugging means watching the shift register.
2. **Producer/Consumer**: the UI or acquisition loop only enqueues data or commands; another loop dequeues and processes them. Use it when the UI must not freeze during slow work, or when acquisition and processing run at different rates. Bound the queue and decide what happens when it fills (drop, block, or alarm); an unbounded queue only postpones the problem until memory runs out.
3. **NI QMH template**: the Queued Message Handler template that ships with LabVIEW. It formalizes Producer/Consumer: an event loop translates UI actions into messages, and a message-handling loop executes them one by one in a Case Structure. It suits medium-sized desktop applications maintained by one person or a small team. It is a template, not a library — the generated code is yours to modify, and yours to maintain.
4. **DQMH**: Delacor's DQMH (now maintained by the DQMH Consortium; version 7.1.2 as of February 2026, distributed via VIPM) turns each function into an independent module on top of QMH. A module has its own message-handling and event-handling loops and exposes only two kinds of events: Requests (others asking it to do something) and Broadcasts (it announcing that something happened). Modules can be singletons or cloneable (for example, controlling several instruments of the same model). DQMH fits multi-module systems, team development, and modules reused across projects. The cost is learning its module structure and naming conventions, and pinning the DQMH version with your code.
5. **Actor Framework (AF)**: ships with LabVIEW and is now open source (ni/actor-framework). Each actor is a class with its own message queue and running loop; actors communicate only through message classes. The launcher is the parent actor, the launched are its children, forming an actor tree along which shutdown and errors propagate. AF fits large applications with many modules, deep hierarchies, and subsystems created and destroyed dynamically. The cost is the steepest object-oriented learning curve: message classes, dynamic dispatch, and nested actor lifetimes must be understood first, and debugging means following message chains rather than a single wire.

| Option | Suitable scale | Learning cost | Team work | Main trade-off |
| ------ | -------------- | ------------- | --------- | -------------- |
| Enum state machine | Single VI, small tools | Low; this chapter suffices | Best for one maintainer | Branches multiply; UI and work block each other |
| Producer/Consumer | Two loops, small-to-medium apps | Low to medium; queues and backpressure | Two people can split by loop | Queue protocol and shutdown order are yours to define |
| NI QMH template | Medium desktop apps | Medium; adapt the template | The message enum is a shared contract | Template code is self-maintained; weak cross-module reuse |
| DQMH | Multi-module systems | Medium to high; module conventions | Clear module boundaries, parallel development | VIPM distribution and version management; heavy for small projects |
| Actor Framework | Large, deeply nested systems | High; LVOOP first | Interfaces are message classes; scales to large teams | Many classes; debugging follows message chains |

Three pieces of advice. First, start with the smallest option that suffices: an enum state machine for a single task, Producer/Consumer when the UI starts to freeze, DQMH or AF only when modules begin to tangle. Bringing AF into a small utility costs more maintenance than the utility itself. Second, choose by team, not by fashion: if the team already knows DQMH, do not mix AF into the same project, and vice versa — their shutdown and error-handling conventions differ, and the seams are where things get dropped. Third, a framework handles communication between modules; it does not replace design inside a module. Inside a DQMH module or an AF actor, a complex flow can still be an enum state machine from this chapter.

## Practice Exercise

* Create a VI that simulates a traffic light controller using a state machine. The front panel should feature three indicators: Red, Yellow, and Green. The controller should loop through the following sequence:
  1. Green light only (for 5 seconds).
  2. Green light flashing + Yellow light (for 2 seconds).
  3. Yellow light only (for 1 second).
  4. Red light only (for 5 seconds).

