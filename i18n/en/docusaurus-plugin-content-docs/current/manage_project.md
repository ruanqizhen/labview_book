# Projects and Libraries

## Project Explorer

### Functionality

The Project Explorer displays the contents of a LabVIEW project in a hierarchical tree structure, showcasing the files and resources used in the application. Developers can organize items logically within the Project Explorer, creating a clean structure regardless of where the physical files reside on disk.

Additionally, developers can analyze the call relationships among VIs. Right-clicking a subVI icon and selecting **Show VI Hierarchy**, or accessing `View -> VI Hierarchy` from the menu, opens a window showing which caller VIs invoke the selected VI and which subVIs it calls in turn.

In the **Files** tab of the Project Explorer, you can manage the physical files and folders on disk directly, eliminating the need to use the operating system's file browser.

The Project Explorer also has built-in source code control (SCC) integration, so files can be checked in and out from within LabVIEW. In practice, though, most LabVIEW teams today manage source code with Git, and LabVIEW has no built-in Git client: commits, branches, and merges happen outside LabVIEW, in a Git command line or an external GUI client. See the Source Code Control section below. Either way, source control is essential for managing version history, branching, and concurrent development in multi-developer environments.


### Hierarchical Structure in Projects

Below is a screenshot of the Project Explorer. It uses a tree structure to organize VIs, controls, libraries, and build settings:

![Project Explorer Window](../../../../docs/images/image531.png)

The top-level item in the tree represents the project itself. A LabVIEW project is saved on disk as an XML-formatted text file with a `.lvproj` extension.

The second level shows the execution targets. By default, you will see **My Computer**, representing the local PC. LabVIEW applications can also be deployed to other targets, commonly CompactRIO (cRIO) controllers, PXI systems, and real-time (RT) targets. If you have the modules for those platforms installed (such as LabVIEW Real-Time or LabVIEW FPGA), those target devices will also appear at this level, as shown below. (NI also sells LabVIEW bundled with common toolkits as the LabVIEW+ Suite; exactly which modules are included depends on the license purchased.)

![A project with multiple target devices](../../../../docs/images/image532.png)

Under each target, you can organize your VIs (`.vi`), controls (`.ctl`), project libraries (`.lvlib`), classes (`.lvclass`), and XControls (`.xctl`). 

- **Dependencies**: Displays files that are called by VIs in the project but are not explicitly added to the project tree. This includes built-in LabVIEW VIs and external files. If a custom subVI appears under Dependencies, it is best practice to move it explicitly into the project structure to ensure it is not lost during deployment.
- **Build Specifications**: Contains configurations for compiling the project into standalone executables (EXEs), dynamic link libraries (DLLs), installers, source distributions, or packed project libraries (PPLs).


### File Structure

A large project typically consists of hundreds of files. To organize them, you can create **Virtual Folders** in the Project Explorer. These folders exist only in the project tree and do not reflect the physical file structure on disk.

Alternatively, you can link a project folder directly to a physical folder on disk. Right-click a virtual folder and select **Convert to Auto-Populating Folder**, then select a directory on disk. This folder will automatically synchronize: adding, removing, or renaming files in the Project Explorer will apply the changes to the disk, and vice versa.

To display the absolute disk paths of files in the project tree, select `Project -> Show Item Paths` from the menu.


### Identifying Link Conflicts

When copying projects for backups or starting a new project based on an existing one, VIs can easily become cross-linked. For example, a VI in the "Project A" folder might accidentally call a subVI located in the "Project B" folder because they share the same file name.

In the **Files** tab of the Project Explorer, files are organized strictly by their physical paths on disk. Checking this tab allows you to identify cross-linked files. In the example below, all files should reside within the "Project One" folder; the appearance of "Project Two" immediately signals a linking error:

![image](../../../../docs/images/image533.jpeg "Viewing the project by physical file structure")

You can resolve cross-linking and move files physically on disk by dragging them to new locations directly within the **Files** tab of the Project Explorer.


### Source Code Control

For multi-developer projects, source code control is essential: it provides backup, version history, branching, and merging. The mainstream choice for LabVIEW projects today is Git. One point needs to be clear up front: LabVIEW has no built-in Git client. Commits, branches, and merges are done outside LabVIEW, using the Git command line or an external GUI client such as TortoiseGit or Sourcetree. The project folder is just an ordinary Git repository, and files such as `.lvproj`, `.vi`, `.ctl`, and `.lvlib` are committed like any other files.

Historically, LabVIEW's built-in SCC integration connected to tools such as Perforce (now Helix Core) and Visual SourceSafe: with the corresponding client installed, you selected the provider under `Tools -> Options -> Source Control`, status icons appeared next to project items, and checkout and check-in could be done from the Project Explorer toolbar or context menu. SourceSafe was discontinued back in 2005 and only shows up in legacy projects; Perforce, now called Helix Core, is still used inside some companies. This is worth knowing as history, but new projects generally should not go down this path.

![Configuring Source Code Control Tool Options](../../../../docs/images/image534.png)

The settings on the options page apply globally to all LabVIEW projects. If a particular project needs different settings, they can be overridden in the Project Properties dialog:

![Project Properties Dialog for Source Code Control Options](../../../../docs/images/image535.png)

![Source Code Control Functionality](../../../../docs/images/image536.png)

Although LabVIEW provides built-in SCC integration, many experienced developers disable it when working with a modern distributed system such as Git and use an external client instead (TortoiseGit, Sourcetree, or the command line). This avoids slowing down the LabVIEW IDE and gives access to more advanced features such as branch management and the staging area. That is consistent with the Git-first workflow described above: LabVIEW edits the VIs, and Git, outside LabVIEW, manages the versions.

Managing LabVIEW source code with Git has a few points that differ from text languages:

- **Enable Separate Compiled Code.** By default, a VI file stores both the source code and the compiled code. Open and save the VI on another machine or in another LabVIEW version, and the binary content of the file can change even though not a single node on the block diagram was touched, so Git reports a pile of spurious "changes". With Separate Compiled Code enabled, the VI stores only its source, and the compiled code lives in a separate compile cache. VI files then change only when the code really changes, which makes version control much cleaner; reusing the cache also makes incremental compiles faster. The option can be set in the VI or project properties, and new projects should turn it on from the start.
- **Write a proper `.gitignore`.** Build artifacts do not belong in the repository. Typical things to ignore include the compile cache, build-specification output folders (the EXEs, installers, and packed libraries you build), installer staging files, and temporary files created while editing. For example, direct all build output into a single `build/` folder and ignore that folder in `.gitignore`. Conversely, text-format project files such as `.lvproj`, `.lvlib`, and `.lvclass` should be committed: they record how the project is organized.
- **Configure LVCompare / LVMerge as Git's diff and merge tools.** A VI is a binary file, so Git's built-in text diff shows nothing useful. LabVIEW ships two command-line tools for this: LVCompare compares two VIs, and LVMerge merges them. Register them as Git's difftool and mergetool, roughly as follows (adjust the paths to your LabVIEW installation):

```ini
[difftool "lvcompare"]
    cmd = '"C:/Program Files/National Instruments/Shared/LabVIEW Compare/LVCompare.exe" "$LOCAL" "$REMOTE"'
[mergetool "lvmerge"]
    cmd = '"C:/Program Files/National Instruments/Shared/LabVIEW Merge/LVMerge.exe" "$BASE" "$LOCAL" "$REMOTE" "$MERGED"'
```

After that, `git difftool` opens each modified VI for a graphical comparison, and `git mergetool` launches LVMerge when a conflict occurs. LVCompare can also be used entirely on its own, outside Git: pass the paths of two VI files to it on the command line. For the exact parameters, consult the help that ships with your installed version.

- **Use the LabVIEW CLI for CI.** LabVIEW provides a command-line interface (LabVIEW CLI) that can build applications and run VIs without opening the development environment GUI. Wiring build specifications, VI Analyzer static checks, and Unit Test Framework tests into a CI pipeline catches broken wires, broken VIs, and failing tests automatically after every commit. Note that the CI runner still needs the matching LabVIEW version and license installed, plus hardware drivers for projects that use them, so LabVIEW CI usually runs on a self-hosted Windows machine rather than an arbitrary cloud runner.

### Comparing and Merging VIs

With source control in place, every version of a VI is recorded. You can roll back to an earlier version when needed, and compare the current version against the previous one to judge whether the latest changes are correct. If they are not, you can discard the current version and go back to a known-good one.

Comparing two VIs is done with LVCompare, a tool that ships with LabVIEW. It does not depend on source control: on a machine with no SCC tool installed at all, you can still select `Tools -> Compare -> Compare VIs` and pick any two VIs by hand, or call LVCompare directly from the command line. Once LVCompare is configured as Git's diff tool, as in the previous section, `git difftool` opens it for you. If a project has the built-in SCC integration configured, the context menu of a VI in the Project Explorer also gains a **Show Differences** entry, but that is only a shortcut into the same comparison feature, not a prerequisite for comparing VIs.

![Comparing VIs](../../../../docs/images/image537.png)

The differences are listed as text in a dialog box. For graphical code, a text list is not very intuitive, so double-clicking any item in the **Details** list opens both VIs and highlights the differing regions on their block diagrams or front panels.

If two developers modify the same VI concurrently, and both changes are needed, you can use LVMerge (via `Tools -> Merge -> Merge VIs`, or through `git mergetool` once it is configured as the merge tool) to combine the two versions:

![Merge VI Tool](../../../../docs/images/image538.png)

Although LabVIEW provides this merge tool, automatically merging graphical code is far harder and riskier than merging text. Complex block-diagram conflicts are often impossible to resolve perfectly with a tool.

Avoid having several people modify the same VI at the same time. Good modular design (splitting a large VI into subVIs) lowers the chance of conflicts. If a conflict does happen, it is usually safer to discard one side's changes, or to reapply them by hand on top of the latest version, than to rely too heavily on automatic merging.

### Application Instances (Execution Environments)

VIs in LabVIEW are identified in memory by their names. In older versions of LabVIEW (prior to 8.0), you could not open two VIs with the same file name (such as `Initialize.vi`) at the same time, even if they were located in different folders. This was a significant limitation.

With the introduction of projects, LabVIEW introduced **Application Instances**. Each target in a project (and the project itself) operates in its own isolated memory space. VIs running in different application instances do not conflict, allowing you to open same-named VIs simultaneously without interference:

![Same-named VIs from different projects can be opened simultaneously](../../../../docs/images/image540.png)

The active application instance name is displayed at the bottom-left corner of the VI window:

![Project name displayed on VI](../../../../docs/images/image539.png)

If you need to use VIs with identical names within the *same* target (for instance, if you have two different instruments that both use a subVI named `Initialize.vi`), you must place them into separate **Project Libraries**.


## Libraries

In software development, "library" often refers to dynamic-link libraries (DLLs) which are compiled binary files containing functions. In LabVIEW, a **Project Library** is a logical container saved on disk as a `.lvlib` file. It groups related VIs, controls, and settings together.

### Creating a Library

To create a library, right-click a target in the Project Explorer and select `New -> Library`. You can add VIs and controls directly to the library and organize them using folders:

![File Organization in a Library](../../../../docs/images/image541.png)


### Namespace Isolation

Standard VIs are identified solely by their filenames.

![VI Name](../../../../docs/images/image542.png)

When a VI is added to a Project Library, its qualified name changes to include the library name as a namespace prefix, formatted as `LibraryName.lvlib:VIName.vi`. For example, a VI named `New.vi` inside `NI_XML.lvlib` is identified in memory as `NI_XML.lvlib:New.vi`:

![VI Name Comprises Library File Name and VI File Name](../../../../docs/images/image543.png)

Because the qualified name includes the library prefix, VIs in different libraries can share the same file name without conflict, even within the same application instance.

Libraries also protect against cross-linking. Without a library, LabVIEW loads VIs by file name alone, so it is easy to load the wrong same-named VI (for example, when two projects both contain a `utils.vi`). Once the VI is in a library, its full name becomes `mylib.lvlib:utils.vi`, and LabVIEW can link to exactly the right file, which makes the code considerably more robust.

*Note: You can nest libraries (e.g., `Parent.lvlib:Child.lvlib:MyVI.vi`), but this can become confusing and is generally discouraged unless necessary.*


### Setting Access Permissions

In large-scale applications, managing dependencies between modules is crucial. In my own development, I have built formatting and parsing modules intended for other team members. The module exposed a few high-level interface VIs (like Open, Read, Write, and Close) and used many low-level helper VIs internally.

Without access control, other developers would discover and call the internal helper VIs directly in their own applications. When I updated the module and modified or deleted those internal helper VIs, it broke the other developers' applications, even though the high-level interface VIs remained unchanged.

Project Libraries solve this problem by allowing you to define access permissions (**Public** or **Private**) for VIs:

![Setting Access Permissions for VIs in a Library](../../../../docs/images/image544.png)

- **Public**: The VI can be called by VIs outside the library. This constitutes the module's API.
- **Private**: The VI can only be called by other VIs within the same library. 

By marking internal VIs as private, you can modify, optimize, or rename them in future updates without worrying about breaking external code, as long as the public API remains stable. You can set permissions on individual VIs or configure permissions for entire folders inside the library.


### LLB Files (a Historical Note)

An LLB file (`.llb` extension) is a format from early versions of LabVIEW; today it only needs to be understood as a legacy artifact. Despite the similar name, it is a completely different concept from the project library (`.lvlib`) discussed above:

- Physically, an LLB is a compressed container file: many VIs are packed into a single `.llb` file, stored flat with no hierarchy, and overly long file names are truncated. Viewing, adding, or removing the VIs inside requires the LLB Manager (`Tools -> LLB Manager`).
- A library (`.lvlib`) is only a logical grouping: its VIs remain individual files on disk, can be organized in nested virtual folders, and carry a namespace plus public/private access permissions.

The reasons not to use LLBs are practical ones. An LLB is one large binary blob: change a single VI out of a hundred inside it, and a version control system such as Git still sees the whole LLB as changed, so the repository grows quickly and the internal change history is invisible. If the file is corrupted, all the VIs inside can be lost together. LLBs originally existed to save disk space, which has not been a real concern for a long time.

For historical reasons, some of the examples and libraries that ship with LabVIEW still exist in LLB form; just open and use them when you meet them. For new projects, organize code with ordinary folders on disk plus library files (`.lvlib`), and do not create new LLBs.
