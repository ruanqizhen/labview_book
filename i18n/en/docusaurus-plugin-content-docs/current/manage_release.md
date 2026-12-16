# Publishing and Distributing Applications

Once the development of your LabVIEW application is complete, you can distribute it to end-users. 

One approach is to provide the source VIs directly, which users can run within their own LabVIEW development environment. Alternatively, for users who do not have the LabVIEW development system, you can compile the application into a standalone executable (EXE) file. Users can run the executable by double-clicking it, requiring only the free **LabVIEW Run-Time Engine** to be installed on their PC.

All deployment tools are integrated within the Project Explorer. Right-clicking **Build Specifications** and selecting **New** displays the available distribution formats: Standalone Application (EXE), Installer, Shared Library (DLL), Source Distribution, Packed Library, Web Service, NI Package, and Zip File. The NI Package option builds a `.nipkg` package for distribution through NI Package Manager, which comes up again later in this chapter.

![Setting Project Publishing Methods](../../../../docs/images/image545.png "Setting Project Publishing Methods")


## Standalone Application (EXE)

### Application Build Specifications

Selecting `New -> Application (EXE)` opens the properties dialog for the application build specification. Building an EXE requires the Application Builder: it is included with LabVIEW Professional, while the Base and Full editions require it as a separate purchase. The Community edition is for non-commercial use only and cannot be used for commercial deployment.

![Application Settings](../../../../docs/images/image546.png "Application Settings")

To configure the build:
1. **Startup VIs**: On the **Source Files** tab, select the main VI (typically the top-level user interface) and add it to the **Startup VIs** list. LabVIEW will compile this VI and automatically bundle all subVIs that it statically calls into the executable.
2. **Always Included**: If your application loads VIs dynamically (e.g., using VI Server calls), LabVIEW cannot detect these relationships at compile time. You must manually add these VIs to the **Always Included** list to ensure they are compiled into the executable.


### Handling File Path Changes after Compilation

When a program reads or writes to external files (such as configuration `.ini` files or databases) using relative paths, compiling the VI into an executable changes the path structure. A program that runs perfectly in the development environment might fail as an executable because it can no longer find its external files.

![File Path Settings](../../../../docs/images/image547.png "File Path Settings")

Consider the VI above, which opens a `Data.ini` file located in the same directory as the current VI. To illustrate the path change, we can display the paths at runtime:

![Display VI and Data File Paths](../../../../docs/images/image548.png "Display VI and Data File Paths")

For comparison, let's say the source VI is stored in `C:\9.3\`, and the compiled executable `TestDir.exe` is placed in `C:\9.3\Application\`:

![Application Path and Filename Setup](../../../../docs/images/image549.png "Application Path and Filename Setup")

Running the application in both environments reveals how the paths differ:

![Running Directly](../../../../docs/images/image550.png "Running Directly")
![Running the Executable](../../../../docs/images/image551.png "Running the Executable")

In the development environment, the VI path is its actual path on disk (`C:\9.3\Main.vi`). 

However, in the compiled executable, the path points to `C:\9.3\Application\TestDir.exe\Main.vi`. 

LabVIEW treats the executable file itself as a virtual directory. If the application attempts to find `Data.ini` in the "same folder" as the VI using the **Strip Path** function once, the resulting path points to `C:\9.3\Application\TestDir.exe\Data.ini`. Since the `.ini` file is not inside the executable, the operation fails.

There are two common solutions to this issue:

1. **Structured Development Paths**: During development, place the main VI in a subfolder (e.g., `C:\9.3\MyApp\Main.vi`) and place the data files in a parent folder (e.g., `C:\9.3\Data.ini`). The relative path from the VI is `..\Data.ini`. When compiled, the executable is built to `C:\9.3\Application\TestDir.exe`, and the data file is placed in `C:\9.3\Application\Data.ini`. The relative path from the VI inside the EXE now requires stripping two levels (`C:\9.3\Application\TestDir.exe\Main.vi` -> strip twice -> `C:\9.3\Application\`), making the relative path `..\..\Data.ini` work in both development and runtime environments.
2. **Conditional Path Resolution**: Determine the execution environment at runtime and calculate the path dynamically. Use the **Application: Kind** property of a Property Node. If it returns `Run-Time System`, the code is running as an executable, and you must strip the path twice to get the folder containing the executable. If it returns `Development System`, you strip the path once:

![Different paths based on runtime environment](../../../../docs/images/image552.png "Obtaining different paths in different runtime environments")

Note also that the VIs inside an EXE are not invariably all at the same level. By default they are packed into the executable, so their paths look like `C:\xxx\xxxx.exe\xxx.vi`, as if they all sat in one virtual folder. But if the build specification is set to preserve the source file hierarchy, or if a VI comes from a packed library (PPL), its path includes the corresponding subfolders or `.lvlibp` level. Do not write path arithmetic that relies on "all VIs in the EXE are at the same level".

A simpler approach is to use the **Application: Directory** property, which returns the folder containing the application (either `LabVIEW.exe` or your custom executable) directly. Better still is the Application Directory VI, described in its own section below, which is the recommended approach today.

A LabVIEW standalone application normally uses a configuration `.ini` file named after the executable (e.g., `TestDir.exe` uses `TestDir.ini`) in the same folder, and you can store application settings in it. Whether that INI file is shipped with the EXE or created automatically at runtime depends on the build specification settings and on what the application writes, so do not assume the file already exists; handle the missing-file case when reading configuration. You can retrieve the application's path and name dynamically using Property Nodes:

![Using the EXE file's name to determine the INI file's name](../../../../docs/images/image553.png "Determining the INI file's name based on the EXE file")

LabVIEW also features the **Default Directory** constant ![](../../../../docs/images/image554.png). In the development environment, it points to the `[LabVIEW]\vi.lib` folder. However, once compiled, the application runs independently of the LabVIEW development environment, and this constant returns an empty path.

If your compiled application really needs to find the LabVIEW installation folder on a machine, it can read the installation information from the Windows Registry, but do not assume the keys are fixed: 32-bit and 64-bit LabVIEW register in different places (the registry redirection view is involved), and components installed through NI Package Manager are not registered in exactly the same way as traditionally installed ones. The more robust approach is to avoid this dependency altogether: ship the files your program needs alongside it, and locate them with the Application Directory VI described next.


### The Application Directory VI

The path calculations above (putting the main VI in a subfolder, checking the **Application: Kind** property to tell development from runtime, and so on) all work, but they rely on the programmer remembering how paths differ between the two states. LabVIEW provides a more convenient tool: the **Application Directory** VI, on the **Programming -> File I/O -> File Constants** palette. It is the recommended approach today.

Its behavior:
- Running in the development environment, it returns the folder containing the current `.lvproj` project file (or the top-level VI's folder when there is no project).
- Running as a built EXE, it returns the real physical folder containing the executable.

So you only need to combine **Application Directory** with a relative path (such as `data.ini`) using **Build Path**, and the code needs no development-versus-runtime conditional at all; the file is found in both states. This also sidesteps the classic beginner's trap: the **Current VI's Path** constant returns `C:\MyApp\Main.vi` in development but `C:\MyApp\App.exe\Main.vi` inside the EXE, with an extra virtual EXE folder level that breaks relative-path arithmetic. Prefer this VI in new code, and migrate hand-rolled path logic in older programs to it where practical.


### Other Settings

The build properties dialog also allows you to configure:
- **Icon**: Define a custom `.ico` file for the executable.
- **Version Information**: Set file and product version numbers, company name, and copyright details.
- **Preview**: View the list of physical files that will be generated and their destination paths before committing to the build.


## Shared Libraries (DLLs)

If you are developing modular code in LabVIEW to be called by other environments (such as C++, Python, or C#), you can compile your VIs into a **Shared Library (DLL)**. Each exported VI becomes a callable function within the DLL.

Select `New -> Shared Library (DLL)` from the build specification menu. Unlike an executable which only needs a single startup VI, you must explicitly specify which VIs will be exported on the **Exported VIs** tab:

![Configuring DLL Export Functions](../../../../docs/images/image556.png "Configuring DLL Export Functions")

Click **Define prototype** to configure the exported C function prototype. You can rename the function (especially if the VI name contains spaces or non-English characters) and define the parameters.

Data types in C differ from LabVIEW data types. For example, a LabVIEW string contains length metadata, whereas C functions expect a null-terminated `char*` pointer, often paired with an integer parameter representing the string buffer length.

When compiling a DLL, LabVIEW generates the `.dll` file, an import library `.lib` file, and a C header `.h` file containing the function prototypes. It is highly recommended to use simple data types (numeric, boolean, flat arrays, and flat strings) for exported functions. If you use complex clusters, LabVIEW exports them as custom structures (e.g., `TD1`, `TD2`), which can be difficult to construct and parse in text-based environments without importing the LabVIEW C-interface APIs (`extcode.h`).


## Source Distributions

### Distributing Source Code

If you are developing a toolkit or library for other LabVIEW developers, you will distribute the code as source VIs. 

To protect your intellectual property and optimize performance for the end-user, you can use the **Source Distribution** build specification (`New -> Source Distribution`). This allows you to package a collection of VIs while applying settings globally:

![Setting VI Properties for Source File Release](../../../../docs/images/image557.png "Configuring VI Attributes for Source Distribution")

In the settings, you can:
- **Apply Password Protection**: Lock the Block Diagrams of the VIs so users can run them but cannot inspect or modify the code.
- **Remove Block Diagrams**: Remove the Block Diagram code entirely. This provides the highest level of IP protection and reduces file sizes, but VIs with removed Block Diagrams are strictly locked to the LabVIEW version they were compiled in (e.g., a VI with its diagram removed in LabVIEW 2021 cannot run in LabVIEW 2022).
- **Remove Front Panels**: Remove the user interfaces of subVIs that do not require visual interaction, reducing memory footprint.


### Customizing the Controls and Functions Palettes

If you are distributing a library of VIs for developers, you can add them to the LabVIEW **Functions Palette** so they can be dragged onto the Block Diagram during programming.

There are two ways to add VIs to the palettes:

1. **Automatic Placement**: Place the VIs in the `[LabVIEW]\user.lib` directory. LabVIEW automatically scans this folder and displays the VIs under the **User Libraries** category on the Functions Palette. *Note: Files or folders starting with an underscore (e.g., `_helper.vi`) are ignored and will not appear on the palette.*
2. **Manual Palette Editing**: Select `Tools -> Advanced -> Edit Palette Set`. This opens the palette set in editing mode. Right-clicking a blank space in the palette opens the edit menu:

![Inserting a VI into the Function Palette](../../../../docs/images/image558.png "Inserting a VI into the Function Palette")

Select `Insert -> VI` and choose the VI you want to add. When finished, click **Save Changes** in the edit dialog box to write the changes to the palette configuration (`.mnu`) files:

![The "Edit Controls and Functions Palettes" Dialog Box](../../../../docs/images/image559.png "The Edit Controls and Functions Palettes Dialog Box")

Normally, dragging an icon from the palette places the VI as a subVI node. However, you can configure an icon to insert the **actual contents** of a template VI directly onto the block diagram (similar to dragging a While Loop structure).

To configure this, create a template VI containing the code nodes and Front Panel controls you want to insert. Add this VI to the palette, right-click its icon in the palette editor, and select **Place VI Contents**:

![Function Palette VI "Place VI Contents" Option](../../../../docs/images/image560.png "Function Palette VI \"Place VI Contents\" Option")

When a developer drags this icon onto their Block Diagram, LabVIEW copies the internal code and controls directly into the target VI rather than instantiating a subVI node. This is highly useful for distributing standard design pattern templates, such as an **Event Loop** or a **State Machine**.


### VIPM vs. NI Package Manager

Two package managers come up again and again when distributing LabVIEW code: VIPM and NI Package Manager (NIPM). Despite the similar names, they serve completely different purposes and should not be confused.

NI Package Manager is NI's official tool for distributing software and drivers. NI's own software, drivers, and run-time engines are installed and updated through NIPM as `.nipkg` packages, obtained from a source called a feed — either NI's online feed or an internal offline feed mirror, for machines without internet access. The NI Package build specification mentioned at the start of this chapter produces a `.nipkg` for NIPM to install, which suits deploying your own application to target machines in the same way NI software is deployed.

VIPM (VI Package Manager), by JKI, targets reusable libraries and add-ons for the LabVIEW development environment. It packages your subVIs into a `.vip` installer; while building the package you can configure where the VIs appear on the Functions palette, attach a license agreement, and declare dependencies on other packages. The user double-clicks the `.vip` file and VIPM takes care of palette configuration and file placement, giving one-click install and uninstall. Dependencies on other VIPM packages can be downloaded automatically from a VIPM repository, or `.vip` files can be carried to an offline machine and installed manually. Since the 2026 Q3 release, VIPM also ships a command-line interface (CLI), so packaging and installation can be scripted in CI.

In short:

| | NI Package Manager (NIPM) | VIPM |
| --- | --- | --- |
| Made by | NI | JKI |
| Main purpose | Installing NI software, drivers, and run-time engines; deploying applications | Installing reusable libraries, add-ons, and toolkits into the development environment |
| Package format | `.nipkg` | `.vip` |
| Palette integration | Does not manage the Functions palette | Places VIs at chosen positions on the Functions palette |
| Dependencies | Resolved and installed from a feed | Resolved from a repository of other VIPM packages |
| Offline use | Internal feed mirrors | Distribute `.vip` files directly |

So: to publish a source library for other LabVIEW developers to program with, VIPM packaging is the professional route; to deploy a finished application to target machines together with its run-time engine and drivers, use NIPM.


## Web Applications

### Remote Front Panels and Web Publishing (Historical Notes)

> **Version warning**: this section describes the traditional approach, part of which has been retired. Since LabVIEW 2022 Q2, the Web Publishing Tool no longer offers the Embedded mode: in a browser, a front panel can only be viewed as a Snapshot or in Monitor mode, and can no longer be controlled. Remote front panels on RT targets have not been supported since 2022 either. HTML pages generated by older versions of web publishing relied on an NPAPI browser plug-in (the LabVIEW Web Player), which modern browsers no longer support, so those pages no longer work at all. Connecting from the development environment via `Operate -> Connect to Remote Front Panel` to another machine running LabVIEW is still available.

First, the principle. Sometimes an operator needs to control a program running on a remote computer — for example, a PC on the factory floor reads data from sensors on a machine tool, while staff in another office need to watch the readings in real time. The traditional approach is to write a program on each computer and exchange data over TCP/IP, which is tedious to develop. LabVIEW's remote front panels and web publishing work differently: the computer running the program hosts a web service, and the remote computer views the front panel — and originally could even control the VI — through that service.

Remote front panels require the same LabVIEW version on server and client. Enable the web server on the server and open the VI to be used remotely; on the client, select `Operate -> Connect to Remote Front Panel`, enter the server's IP address and the VI name, check **Request Control**, and connect. The server VI's front panel then appears in a local window, ready to operate. On the server, `Tools -> Remote Front Panel Manager` shows and can disconnect active connections.

![Remote Front Panel](../../../../docs/images/image562.png "Remote Front Panel")

Web publishing let the client use only a browser: on the server, the Web Publishing Tool (`Tools -> Web Publishing Tool`) generated an HTML file for the selected VI in the web server root directory (by default `[LabVIEW]\www`), and the client simply opened that page in a browser. Subject to the version warning above, the browser can now only show a snapshot or a monitored view; operating controls in the web page, as was once possible, no longer works, and the older NPAPI plug-in pages do not open at all.

![Web Publishing Tool](../../../../docs/images/image564.png "Web Publishing Tool")

### Modern Web Solutions

If users need to control a LabVIEW program from a phone or a modern browser, the industry-standard approach today is to separate the interface from the logic:

- **LabVIEW Web Services + a web front end**: write Web Services in LabVIEW that expose a standard RESTful API (returning JSON or XML), and build the browser interface with HTML5/JavaScript (a text-based web framework such as Vue or React). This is the direction NI now recommends.
- **G Web Development Software**: NI's graphical web development tool, formerly the LabVIEW NXG Web Module; the web programs written with it are called WebVIs. It lets you build plug-in-free HTML5/JS pages graphically, much like writing a VI, talking to Web Services on the back end. Note the caveats: G Web requires its own license, and the pages it produces are deployed through SystemLink or a self-hosted web server. Its last feature release was 2022 Q3, and it moves to Limited Support on 2027-12-01. NI's advice is to migrate toward text-based web frameworks plus LabVIEW Web Services, which new projects should factor into the choice.

### Web Services

Web services relate to web publishing much as a shared library relates to an application. Web publishing gives the user a complete application with a user interface, accessible from other computers. A web service does not provide a complete application; it exposes the functionality of individual VIs, so that applications running on other computers can call that functionality directly. In the modern web approach above, the front-end page is calling exactly these web services.

The functionality a web service exposes runs on the server. The client sends the function to call and its parameters to the server, the server processes them, and the result is returned to the client.

To create a Web Service, right-click **Build Specifications** and select `New -> Web Service`. You can map specific VIs to URL paths, allowing them to act as web API handlers.


## Installers

A standalone application or shared library cannot simply be copied to another computer and run: LabVIEW-built programs depend on the LabVIEW Run-Time Engine, which many computers do not have installed. Professional software therefore ships with an installer that places each component in the right folder on the target machine, creates Start menu entries, writes registry information, and so on.

Building a very complex installer still calls for a dedicated installer-authoring tool, but for the basics — creating shortcuts, adding an uninstall entry to "Add or Remove Programs", and the like — the build specifications in LabVIEW are enough.

Select `New -> Installer` from the build specifications menu. On the **Source Files** tab, specify the files to install:

![Configuring the Installer](../../../../docs/images/image566.png "Configuring the Installer")

The files installed on the target machine can be individual VIs from the project, but more commonly they are the built application, shared library, source distribution, or web service, so you can also select the output of other build specifications in the project. To make the program run on a machine without the Run-Time Engine, select the engines and other components to bundle on the **Additional Installers** tab:

![Selecting the Runtime Engine to Install](../../../../docs/images/image567.png "Selecting the Runtime Engine to Install")

Run-time engines and drivers are not small: an installer that bundles the Run-Time Engine and common drivers is typically several hundred megabytes, and with many components it reaches gigabyte size. Sometimes the program being distributed is itself tiny, and carrying something many times its size seems wasteful; if you can guarantee the target machine already has the required components, leaving the Run-Time Engine out of the installer is a reasonable choice.

For a formal release, a few more things are worth considering:

- **Code signing**: sign the generated EXE and installer (with a timestamp), so users do not see unknown-publisher warnings during installation and antivirus false positives become less likely.
- **Deploying through an NIPM feed**: instead of a traditional installer, build the application as an NI Package (`.nipkg`) and publish it to an internal NIPM feed. Target machines install and upgrade it through NI Package Manager, which also handles the required Run-Time Engine and drivers; environments without internet access can use an offline feed mirror.
- **SBOM**: since LabVIEW 2026 Q3, build specifications can automatically generate an SBOM (software bill of materials) recording which components, and which versions, are included in the product. Customers with supply-chain security requirements increasingly expect one with delivery.


## Zip Files

Select `New -> Zip File` in the build specifications to package the required files into a compressed archive that the user simply extracts, with no installer step. Note that a zip file only skips the installation step; it does not free the program from its run-time environment. The extracted EXE still depends on the LabVIEW Run-Time Engine and drivers being installed on the target machine beforehand, and without them the program will not run. It is therefore not a truly portable "green" package that runs on any machine you copy it to; it suits situations where the target environment is already prepared, or distributing content that needs no installation, such as data and configuration files.


## Packed Project Libraries (PPL)

First, let us clear up an outdated impression: the LabVIEW project (`.lvproj`) is not a recent invention — it has existed since LabVIEW 8.0 (2005). A software product can perfectly well be split across several projects: the main program is one project, each functional module is its own project, the modules are compiled into packed libraries (see below), and the main program references those packed libraries, with dependencies between modules where needed. Each module can then be developed and compiled independently. Combined with Separate Compiled Code, described in the previous chapter, compilation reuses the cache incrementally instead of recompiling every file from scratch. "All VIs must live in a single project and everything recompiles every time" is not the reality of LabVIEW today.

Some companies ship not an executable but a functional library for other programs to call. Distributing such a module as source VIs forces the source into the user's project, which is unreasonable; distributing it as a DLL makes it awkward to call from LabVIEW.

To address this kind of modular distribution, LabVIEW 2010 introduced a new file format: the Packed Project Library (file extension `.lvlibp`), which combines some advantages of the project library (`.lvlib`) and the old LLB format.

Consider a project containing a library named `My Algorithm Library.lvlib`:

![Project for generating a packed library](../../../../docs/images/image568.png "Project for generating a packed library")

Right-click **Build Specifications** and select `New -> Packed Library` to configure the PPL:

![Selecting contents for the packed library](../../../../docs/images/image569.png "Selecting contents for the packed library")

This compiles the library into a single `.lvlibp` file. Users can open this file to view and call the public VIs, while the private VIs remain compiled, hidden, and protected:

![Viewing Contents in Packed Project Library](../../../../docs/images/image570.png "Viewing Contents in Packed Project Library")

You can add this `.lvlibp` file directly to another LabVIEW project:

![Using Packed Project Library](../../../../docs/images/image571.png "Using Packed Project Library")

### Packed Libraries vs. Standard Libraries

- **Standard Library (`.lvlib`)**: A logical grouping of individual VI files on disk. The VIs remain editable, and their source code is exposed.
- **Packed Library (`.lvlibp`)**: A compiled, single-file binary containing all the library's VIs and resources. The VIs inside are read-only and pre-compiled. Private VIs are completely hidden.

### The Trade-offs of Packed Libraries (PPL)

PPLs are very useful for plug-in architectures, but they come with a constraint that regularly troubles architects: strong version and platform dependence.

- **Strict LabVIEW version binding**: A packed library is a compiled binary. If you compile a PPL with LabVIEW 2025 Q3, the main program (or another PPL) that calls it must also run under LabVIEW 2025 Q3; upgrading to 2026 Q1 means recompiling the PPL. Unlike ordinary source VIs, it cannot be automatically upgraded and recompiled by a newer LabVIEW version.
- **Strict platform and bitness binding**: A PPL compiled for 32-bit Windows can never be called from 64-bit LabVIEW or on a Linux RT system. You must compile a separate PPL for every target platform you deploy to.
- **No direct downgrade**: A PPL itself cannot be saved back with Save for Previous. To support an older LabVIEW version, you must keep the source VIs, Save for Previous the source to the target version, and then recompile the PPL in that version. Publishing a PPL therefore does not remove the need to version-control its source.

So if your code must reach developers using many different LabVIEW versions, distribute source code or a VIPM package; if the code is only integrated into internal projects pinned to a specific version, PPLs will greatly shorten compile times.
