# Integrating External Programs and Components

LabVIEW can connect to and integrate a wide variety of external programs and components, often more easily than when working with DLLs.

## Python

For those interested in learning the Python programming language, this webpage comes highly recommended: https://py.qizhen.xyz.

### Installing Python

LabVIEW's Python integration relies on the local Python interpreter, necessitating the installation of Python on your computer. Each LabVIEW version supports only a specific range of Python versions, and that range keeps moving:

| LabVIEW version | Supported Python versions |
| --- | --- |
| 2018 | Python nodes introduced |
| 2021 | Python 3.6–3.9 (support for Python 2.7 removed) |
| 2023 Q1 | Python 3.10 added; Open Anaconda Python Session and Open Venv Python Session nodes added |
| 2025 Q1 | Python 3.11 and 3.12 added; supported range is Python 3.9–3.12 |
| 2026 Q3 | Python 3.13 and 3.14 added; supported range is Python 3.9–3.14 |

Note that Python 3.11 and 3.12 were only added in LabVIEW 2025 Q1; earlier versions of LabVIEW (including 2023 Q3) cannot call them. For a new project, choose a version that is both within your LabVIEW's supported range and still maintained by the Python project; do not build on versions that have reached end of life. Always check NI's official LabVIEW–Python compatibility table, or the readme of your installed LabVIEW, to confirm the supported range before creating an environment. Furthermore, Python code called by LabVIEW may require specific library versions. To prevent compatibility issues between different Python versions and libraries, it is advisable to use professional tools to manage your environments. The most popular environment management tool for Python is Conda. The leading installation packages in the open-source community that include Conda and Python are [Miniconda](https://docs.conda.io/en/latest/miniconda.html) and [Anaconda](https://www.anaconda.com/). Miniconda offers a streamlined package containing only the core libraries, with additional libraries installable as needed, making it ideal for beginners. In contrast, Anaconda's installer is roughly ten times larger than Miniconda's because it pre-installs nearly all commonly used scientific libraries.

When downloading the installer, ensure you choose the correct bitness (64-bit or 32-bit). This must align with your LabVIEW installation; 64-bit LabVIEW can only interface with 64-bit Python, and 32-bit LabVIEW with 32-bit Python.

On Linux, if Conda is configured to initialize automatically upon opening the terminal, you will notice the active environment name in your command prompt. If you prefer not to activate the base Conda environment by default, you can disable this feature with the following command:

```sh
conda config --set auto_activate_base false
```

For Windows users, Conda can be accessed via the Anaconda Prompt or PowerShell window created in the Start Menu during installation.

To avoid conflicts with other Python programs, it is best practice to create a dedicated environment for the Python code that LabVIEW will call. You can create a new environment named `lv` and specify the Python version. The example below uses Python 3.12 (supported by LabVIEW 2025 Q1 and later; if you use an earlier LabVIEW, check the table above first and pick a supported version):

```sh
(base) qizhen@deep:~$ conda create --name lv python=3.12
```

The `conda env list` command displays all environments you have created along with their file paths. Keeping track of this path is important, as it will be needed when configuring LabVIEW to call Python code.

```sh
(base) qizhen@deep:~$ conda env list
# conda environments:
#
base                  *  /home/qizhen/anaconda3
lv                       /home/qizhen/anaconda3/envs/lv
```

In the list above, `lv` is the newly created environment, while `base` is the default. To configure or test the new environment, you must switch to it using the `conda activate` command:

```sh
(base) qizhen@deep:~$ conda activate lv
(lv) qizhen@deep:~$ 
```

Notice how the active environment name in the command prompt has changed from `(base)` to `(lv)`. Now you can configure the environment (for example, by installing libraries via `pip` or running scripts).


### Methods for Integrating Python

Prior to LabVIEW 2018, integrating Python required running the Python interpreter as an external process (e.g., executing a command-line script using the System Exec VI). While this approach is still useful for other scripting languages, LabVIEW has since introduced three specialized nodes for direct Python integration.

![Integrating Python](../../../../docs/images_2/z113.png "Integrating Python")

These three nodes are:
- **Open Python Session**: Initializes the Python interpreter. It requires the **Python version**, which must fall within the range your LabVIEW supports (see the table above). The screenshot above dates from the author's LabVIEW 2021 setup, which supported only Python 3.6–3.9 and therefore shows `3.9`; in new programs, enter a supported version for your LabVIEW, such as 3.11 or 3.12. It also requires the **Python path** (the directory path to the specific Python interpreter, which is particularly important if you have multiple environments installed).
- **Python Node**: Calls a specific function within a Python script. The **module path** refers to the file path of the `.py` script, and the **function name** is the name of the function to invoke. The terminals at the bottom of the node are adjustable, allowing you to pass parameters and retrieve return values. Configuring the Python Node is much easier than configuring a CLFN because data types are specified using standard LabVIEW controls or constants connected to the inputs.
- **Close Python Session**: Terminates the Python interpreter session and frees resources once execution is complete.

Since LabVIEW 2023 Q1, there are two more convenient ways to open a session: **Open Anaconda Python Session** and **Open Venv Python Session**. They start the interpreter directly from an Anaconda environment or a Python venv virtual environment, respectively, sparing you from filling in the interpreter path and version by hand. Prefer the former when you manage environments with Conda, and the latter when you use venv; the plain Open Python Session remains the choice when pointing at a specific interpreter installation.


### Creating a Test VI

Creating an external `.py` script file and switching back and forth between LabVIEW and a text editor can be tedious during development. To streamline testing, you can write the Python code directly in a string constant on the Block Diagram, write it to a temporary file at runtime, and execute it using the Python Node:

![Executing Python Code Directly](../../../../docs/images_2/z114.png "Executing Python Code Directly")

If the Python code in the string constant contains only one function, we can use the [Match Regular Expression node](data_string#match-regular-expression) to automatically extract the function name from the code.

Wrapping this logic into a subVI makes execution even more convenient. The main challenge in creating such a subVI is that the inputs and outputs of the Python Node are polymorphic and dynamic. If you want to create a subVI with a variable number of parameters and dynamic data types, you can implement it as an [XNode](oop_xnode).

Since developing an XNode is complex, a simpler compromise is to package everything except the Python Node and the Close Python Session node into a helper subVI:

![Sub-VI for Loading Python Code String](../../../../docs/images_2/z115.png "Sub-VI for Loading Python Code String")

With this helper subVI, the main demonstration VI becomes clean and streamlined:

![Demonstration VI for Executing Python Code](../../../../docs/images_2/z116.png "Demonstration VI for Executing Python Code")


### Setting Input and Output Parameters

The Python code in the demonstration VI is simple, consisting of a single function named `my_add`:

```python
def my_add(a, b):
    return a + b
```

This function takes two input parameters, `a` and `b`, and returns their sum. When integers `2` and `3` are passed from LabVIEW, the result is `5`.

Because Python is dynamically typed, you do not need to declare variable types in the Python script. The interpreter resolves types at runtime. Consequently, you can pass different data types to the same Python function. For instance, passing the floating-point numbers `2.6` and `3.7` to `my_add` returns `6.3`.

![Utilizing Floating-Point Parameters](../../../../docs/images_2/z117.png "Utilizing Floating-Point Parameters")

Strings are also supported: passing `"2"` and `"3"` to the function concatenates them, yielding `"23"`.

![Employing String Parameters](../../../../docs/images_2/z118.png "Employing String Parameters")

Arrays behave similarly: passing `[2, 3]` and `[4, 5]` to the function concatenates them into `[2, 3, 4, 5]`.

![Leveraging Array Parameters](../../../../docs/images_2/z119.png "Leveraging Array Parameters")

Clusters can also be passed, though their behavior in Python might be unexpected. Cluster data passed to Python is represented as a tuple. Since LabVIEW 2021, if every element of the cluster carries a label, it is converted to a named tuple instead: in Python you can then access elements both by index (such as `x[0]`) and by the cluster element's label (such as `x.element_name`), which is much more readable. A cluster whose elements have no labels yields only a plain tuple, so add labels to every element if you want a named tuple. The `+` operator on tuples concatenates them. Therefore, passing the clusters `(2, 3)` and `(4, 5)` to the Python function returns a cluster with four elements: `(2, 3, 4, 5)`.

![Applying Cluster Parameters](../../../../docs/images_2/z120.png "Applying Cluster Parameters")

If you pass mismatched data types (such as a float and a string), the Python interpreter will throw a runtime error because Python does not support implicit addition/concatenation of disparate types.

You can include type hints in your Python code as shown below:

```python
def string_concat(a: str, b: str) -> str:
    return a + b
    
print(string_concat(2, 3))
```

However, these type hints are merely recommendations and are not enforced by the standard Python runtime at execution. LabVIEW can still pass other data types to this function without causing an error.

When numeric, string, or cluster (tuple) parameters are passed to a Python function, they are passed by value. Any modifications made within the Python function do not affect the original variables in LabVIEW. If you need to return modified data, you must do so via the function's return value.

Arrays (lists in Python) must likewise obey LabVIEW's dataflow rules: the Python function may modify the list internally, but the modified result has to come back to LabVIEW through an output terminal or the return value configured on the Python Node, as explained further below. Consider the following example:

![Utilizing Array Outputs](../../../../docs/images_2/z121.png "Utilizing Array Outputs")

This VI invokes a Python function named `append_array`, which has no return value. The function accepts a string array `a` and a string `b`. Inside the function, the value of `b` is duplicated and concatenated (e.g., `"pig"` becomes `"pigpig"`). The modified string is then appended to the array `a`.

When running the VI, the `a out` control displays `["dog", "cat", "pigpig"]`, so the Python function's change to array `a` is visible — not because arrays are passed by reference, but because the Python Node has an output terminal configured for `a` and wired to `a out`, and the modified data flows out of that terminal. The string `b` is passed by value, so the modification remains local to the Python session, leaving the `b out` control unchanged as `"pig"`.

Python functions can return multiple values. For instance, executing the following script results in `x = 5` and `y = "pig"`:

```python
def return_both(a, b) -> str:
    return a, b
    
x, y = return_both(5, "pig")
```

In LabVIEW, you can receive these multiple return values as a Cluster. Running the VI below, you will see that the Cluster control `return value` contains `(5, "pig")`:

![Returning Multiple Data](../../../../docs/images_2/z122.png "Returning Multiple Data")

LabVIEW only supports passing simple data types (numbers, strings, arrays, and clusters) to Python functions. Complex types, such as classes and dictionaries/maps, cannot be directly mapped. To work with complex data structures, you must either break them down into simpler types or serialize them into formats like [JSON or XML](data_string) before passing them.

#### Arrays and Mutable Objects

An array corresponds to a list in Python. Python itself passes object references, and a list is a mutable object, so a function modifying it with a method such as `append` looks like pass-by-reference. On the LabVIEW side, however, data is converted between a LabVIEW array and a Python list, and the whole call must follow LabVIEW's dataflow rules.

So if you modify an input array inside the Python function, you must configure the corresponding output terminal (or the return value) on the Python Node and wire that output terminal into the rest of the program to get the modified data back in LabVIEW. This is not like a C pointer modifying the LabVIEW input control in place; LabVIEW still follows its left-in, right-out dataflow principle. If you wire only the input and not the output, the array in the subsequent LabVIEW code remains unchanged, unaffected by the Python code.


### Case Study: QR Code Generation

While many tasks can be accomplished directly in LabVIEW, Python has a massive open-source community that provides libraries for specialized domains like machine learning and image processing. In artificial intelligence, for example, the mainstream deep-learning frameworks (such as PyTorch, which evolved from the Lua-based Torch project) all use Python as their primary interface, and the related models, tools, and community resources tend to appear in the Python ecosystem first.

Let's look at a practical task: generating a QR code. LabVIEW does not natively support QR code generation. In Python, however, this can be done easily using the `qrcode` library. First, install the library in your Conda environment (the output below was recorded years ago in a Python 3.9 environment; with an environment created at a currently supported version, the package version numbers will differ, but the steps are the same):

```
(base) qizhen@deep:~$ conda activate lv
(lv) qizhen@deep:~$ pip install qrcode[pil]
Collecting qrcode[pil]
  Downloading qrcode-7.3.1.tar.gz (43 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 43.5/43.5 kB 2.7 MB/s eta 0:00:00
  Preparing metadata (setup.py) ... done
Collecting pillow
  Downloading Pillow-9.2.0-cp39-cp39-manylinux_2_28_x86_64.whl (3.2 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 3.2/3.2 MB 4.4 MB/s eta 0:00:00
Building wheels for collected packages: qrcode
  Building wheel for qrcode (setup.py) ... done
  Created wheel for qrcode: filename=qrcode-7.3.1-py3-none-any.whl size=40386 sha256=ff22258cd1a100c88e4636b93a077a5ad0319933e434e098140210242f0637c
  Stored in directory: /home/qizhen/.cache/pip/wheels/93/54/16/55cec87f8d902ed84b94ab8fdb7e89ae115806e130bc83b03
Successfully built qrcode
Installing collected packages: qrcode, pillow
Successfully installed pillow-9.2.0 qrcode-7.3.1
(lv) qizhen@deep:~$ 
```

The `qrcode` library uses `Pillow` (the Python Imaging Library, PIL) for image generation, so installing `qrcode[pil]` installs both.

With the libraries installed, we can write a VI that uses a string of Python code to generate a QR code:

![QR Code Generation Program](../../../../docs/images_2/z123.png "QR Code Generation Program")

This VI defines a Python function named `gen_qrcode` that imports `qrcode` and saves the generated image to a temporary file. The path to this file is returned to LabVIEW, which reads and displays it on the Front Panel using a standard image control:

![Generated QR Code](../../../../docs/images_2/z124.png "Generated QR Code")

You can scan this QR code to visit the book's website.


## ActiveX

First, a note on where this section stands: ActiveX is a legacy technology on the Windows platform. It is kept here for maintaining old systems and for calling services that still expose a COM interface, such as Office automation — not as a recommendation for new projects. A few landmark retirement dates: Flash support ended at the end of 2020, Internet Explorer was retired in June 2022, and the Windows Media Player ActiveX control has aged along with that generation of the Windows ecosystem. The old practice of embedding web pages, Flash animations, and media players into the front panel via ActiveX should not be copied today: for web browsing, use the native Web Browser front-panel control provided since LabVIEW 2026 Q1 (see below), and for other needs, look for native controls or .NET solutions first.

ActiveX also comes with two hard constraints: it is available only on Windows, and the control's bitness must match LabVIEW's — 32-bit LabVIEW can only load 32-bit ActiveX controls, and 64-bit LabVIEW only 64-bit ones. Many old controls exist only in 32-bit versions, which is a common reason legacy programs are hard to migrate to 64-bit LabVIEW.

### ActiveX Controls

ActiveX controls utilize Microsoft's Component Object Model (COM) interface to allow reusable software components to be embedded into host applications (containers). Originally designed for Internet Explorer, ActiveX controls establish standard interfaces that allow containers to interact with external components without needing to modify the components' source code.

While creating ActiveX controls in LabVIEW is complex and rarely done, embedding third-party ActiveX controls in a LabVIEW application used to be very straightforward: web browsers, Flash animations, and media players were added to the front panel this way. But as noted above, the platforms those uses depended on — Flash, IE, and their contemporaries — have been retired, and today this material matters mainly when maintaining old programs.

This section focuses on how to call ActiveX controls in LabVIEW. For the technical details of ActiveX specifications, refer to specialized documentation.

### Calling ActiveX Controls

To use an ActiveX control, place an **ActiveX Container** on the Front Panel (located under `Modern -> Containers` on the Control Palette). Right-click the container and select **Insert ActiveX Object** to display a list of all registered ActiveX controls on your system:

![Selecting an ActiveX Object](../../../../docs/images/image366.png)

Note that some controls in the list require specific licensing or developer keys and may not work directly without proper authorization.

#### Web Browsing

To browse the web on the front panel today, the first choice is the native Web Browser front-panel control provided since LabVIEW 2026 Q1: it comes with LabVIEW itself, does not depend on the IE engine, renders modern web pages correctly, and has none of ActiveX's bitness or registration problems. The ActiveX approach below is kept only as a reference for maintaining old programs.

The old approach embeds the ActiveX browser control provided by IE: insert the **Microsoft Web Browser** control into an ActiveX container on the Front Panel. This control is built on the IE engine; IE was retired in June 2022, many modern web pages will not display correctly in it, and it should not be put into new programs.

In recent versions of LabVIEW, common .NET and ActiveX controls (such as the web browser and Windows Media Player) are pre-configured on the Control Palette under the **.NET & ActiveX** category for easy access:

![ActiveX Control Palette](../../../../docs/images/image367.png)

When maintaining an old program that displays a webpage this way, call the `Navigate` method of the browser control on the Block Diagram using an **Invoke Node** (in new programs, use the native Web Browser control mentioned above instead):

![Using the 'Navigate' Method of the Browser Control](../../../../docs/images/image368.png)

Executing the program will render the webpage inside the container on your Front Panel:

![Web Browsing Interface](../../../../docs/images/image369.png)

ActiveX controls expose a large number of properties and methods. You can consult the manufacturer's documentation for the specific control you are using to leverage all of its capabilities.

#### Playing MP3 Music and Video (Legacy Example)

The Windows Media Player ActiveX control provides media playback capabilities, a common approach in years past; the control has aged along with the old Windows ecosystem, new programs should not depend on it, and it is kept here only as an example for maintaining old programs. Below is an example Front Panel utilizing Windows Media Player:

![VI Front Panel with Windows Media Player ActiveX Control](../../../../docs/images/image370.png)

Here is the corresponding Block Diagram that controls the media playback:

![Block Diagram for Implementing Media Playback](../../../../docs/images/image371.png)


### ActiveX Control Events

In addition to properties and methods, ActiveX controls can trigger events (for example, clicking a button on a toolbar control triggers a `ButtonClick` event).

Since LabVIEW's native Event Structure cannot directly capture these external events, you must use a callback mechanism. To register a callback for an ActiveX event, use the **Register Event Callback** node (located under `Connectivity -> ActiveX` on the Function Palette).

This node requires three inputs: the ActiveX control reference, the callback VI reference, and user parameters. Connect the control reference to the top-left input, and select the desired event from the dropdown list (e.g., `ButtonClick`):

![Selecting an ActiveX Event](../../../../docs/images/image373.png)

The **User Parameter** input accepts data of variant type, allowing you to pass arbitrary data to the callback VI. For example, you can pass a reference to a user-defined event so that the callback VI can notify the main event loop. (For details on user-defined events and callback VIs, see [User Interface Design Patterns](pattern_ui#callback-vis).)

Once the event is selected, right-click the **VI Reference** input and select **Create Callback VI**:

![Creating a Callback VI](../../../../docs/images/image374.png)

LabVIEW automatically generates a callback VI template with the correct inputs: `Event Common Data`, `Control Reference`, `Event Data`, and `User Parameter`.

![Front Panel and Block Diagram of the Newly Created Callback VI](../../../../docs/images/image375.png)
![Front Panel and Block Diagram of the Newly Created Callback VI](../../../../docs/images/image376.png)

The `Event Data` cluster contains parameters passed by the ActiveX control. For a toolbar click, it includes a reference to the clicked button, allowing you to read properties like its `Key` (label).

In this example, the callback VI reads the clicked button's label and generates a corresponding LabVIEW user-defined event named after it. Unused inputs on the Block Diagram should be left connected to preserve the interface.

![Event Handling Process](../../../../docs/images/image377.png)

This mechanism translates the ActiveX event into a standard LabVIEW event, allowing you to handle it in a centralized Event Structure in the main program:

![Managing the 'Stop' Button Event in the Main Program](../../../../docs/images/image378.png)


### ActiveX Documents

ActiveX documents allow files from applications like Microsoft Office to be displayed and edited directly within an ActiveX container in LabVIEW (for example, embedding an Excel chart):

![Inserting a Chart ActiveX Document](../../../../docs/images/image379.png)

Unlike ActiveX controls, ActiveX documents cannot be programmatically controlled. To edit the embedded document, right-click it and select **Edit Object**. This launches the document's native editor (e.g., Microsoft Excel) in place or in a separate window:

![Editor for a Chart ActiveX Document](../../../../docs/images/image380.png)

The resulting display will reflect your edits:

![Using a Chart ActiveX Document](../../../../docs/images/image381.png)


### ActiveX Automation

ActiveX automation allows LabVIEW to create and control out-of-process COM servers that do not have graphical user interface controls.

To instantiate an ActiveX automation server, use the **Open Automation Refnum** node (located under `Connectivity -> ActiveX` on the Function Palette). Drag the node onto the Block Diagram, right-click the **Automation Refnum** input, and select the ActiveX class.

![Creating an ActiveX Object](../../../../docs/images/image382.png)

For example, to use Microsoft's Text-to-Speech (TTS) service, select the **Microsoft Speech Object Library** type library and choose the **ISpeechVoice** class:

![Selecting ActiveX Object Dialog Box](../../../../docs/images/image383.png)

This creates the automation refnum. You can then use standard Property Nodes and Invoke Nodes to set properties or call methods. Calling the `Speak` method of `ISpeechVoice` with a string will play the audio through your speakers:

![Text-to-Speech](../../../../docs/images/image384.png)


## .NET

Microsoft's .NET platform offers a massive class library and ecosystem of services. Using .NET objects in LabVIEW resembles using ActiveX (construction, properties, methods, events), but first you must distinguish two completely different lines; pick the wrong one and the assembly will not load at all:

| | .NET Framework 4.8 | .NET 8 |
| --- | --- | --- |
| Status | Legacy runtime on Windows; Microsoft only maintains it | Modern cross-platform runtime, still evolving |
| LabVIEW support | Supported for a long time | Preview in 2024 Q3; officially supported on Windows since 2025 Q1; extended to Linux in 2026 Q3 |
| Front-panel container | Supported: WinForms controls in a .NET container | Not supported: the front-panel .NET container remains .NET Framework 4.8 / WinForms only |
| Typical use | Maintaining old programs; embedding ready-made WinForms controls on the front panel | Calling modern class libraries on the block diagram (data processing, communication, third-party SDKs) |

In other words, embedding a .NET control on the front panel still means .NET Framework 4.8 and WinForms, while using .NET 8 class libraries means calling them from .NET nodes on the block diagram, with no front-panel container involved. Assemblies from the two lines cannot be mixed: an assembly compiled for .NET Framework cannot be loaded in a .NET 8 session, and vice versa, so confirm an assembly's target framework before referencing it.

On the block diagram, .NET objects are used through the nodes on the `Connectivity -> .NET` palette: the Constructor Node creates an object, the Property Node reads and writes properties, the Invoke Node calls methods, and events are handled by registering a callback VI with the Register Event Callback node (much like ActiveX event callbacks: the callback turns the notification into a LabVIEW user event for the Event Structure). Close the reference with Close Reference when you are done. See [Network Services, .NET, and ActiveX Interfaces](vi_server_for_net) for a fuller treatment.

The example below shows the front-panel container, which belongs to the .NET Framework / WinForms line and is already outdated; it is kept only as a maintenance reference. To use a .NET control, place a **.NET Container** on the Front Panel and select the desired assembly and class. For example, you can embed the .NET **WebBrowser** control from the `System.Windows.Forms` assembly:

![Selecting the Web Browser .NET Control](../../../../docs/images/image385.png)

To load a webpage, call its `Navigate` method using an Invoke Node:

![Browsing a Webpage](../../../../docs/images/image386.png)

Be aware that this WinForms WebBrowser control is built on the IE engine and is a legacy component; IE was retired in June 2022, and most modern web pages will not display correctly in it. For web browsing on the front panel in a new program, use the native Web Browser front-panel control provided since LabVIEW 2026 Q1, not this control.


## Running System Executables (EXE)

Using the **System Exec** VI (located under `Connectivity -> Libraries & Executables`), LabVIEW programs can launch external applications or run command-line scripts. This allows you to launch notepad, open a web page in the default system browser, or run batch scripts.

The example below demonstrates how to launch Notepad from LabVIEW:

![Invoking Other Applications](../../../../docs/images/image387.png)

For more examples, refer to the `Calling System Exec.vi` sample located in the `[LabVIEW]\examples\comm` directory.
