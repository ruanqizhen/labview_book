# Network Services, .NET, and ActiveX Interfaces

This chapter covers three kinds of interface that reach beyond a single VI: calling .NET class libraries on the block diagram, remotely calling VIs on another computer through the VI Server, and communicating with other programs over network protocols such as Web Services. The ActiveX / COM interface at the end is a legacy interoperation mechanism on Windows, kept here for maintaining old systems.

## The .NET Interface

LabVIEW can call .NET class libraries directly on the block diagram, which is now one of the main ways to connect with the modern software ecosystem. First, distinguish the two lines:

- **.NET Framework 4.8**: the legacy runtime on Windows, which Microsoft only maintains. LabVIEW has supported it for a long time, and the front-panel .NET container (embedding WinForms controls on the front panel) still exists only on this line.
- **.NET 8**: the modern cross-platform runtime. LabVIEW offered preview support in 2024 Q3, officially supported it on Windows starting in 2025 Q1, and extended it to Linux in 2026 Q3. It can only call class libraries on the block diagram; it cannot place controls in a front-panel container — the front-panel .NET container remains .NET Framework 4.8 / WinForms only.

Assemblies from the two lines cannot be mixed: an assembly compiled for .NET Framework cannot be loaded in a .NET 8 session, and vice versa. Before referencing an assembly, confirm that its target framework matches the runtime your LabVIEW session uses.

### Common Nodes

The nodes for calling .NET objects are on the `Connectivity -> .NET` function palette, and the basic flow is:

1. **Constructor Node**: select an assembly and class and create an object instance; the output is a reference to the object. Static classes need no construction — select the class and its static members directly in an Invoke Node or Property Node.
2. **Property Node**: wire in the object reference and read or write the object's properties.
3. **Invoke Node**: wire in the object reference and call the object's methods; parameters and return values appear as terminals.
4. **Close Reference**: close the reference when you are done with the object, releasing the resources it holds. Leaked references are the same class of problem as unclosed files or queues: a long-running program gradually exhausts resources.

### Registering Event Callbacks

The LabVIEW Event Structure cannot capture events raised by .NET objects directly. Use the Register Event Callback node to register a callback VI: wire the object reference to the node, select the event to handle from the drop-down list, then right-click to create the callback VI. LabVIEW generates the callback VI's terminals from the event signature automatically, and you can also pass a **User Parameter** to carry data the main program needs (for example, a reference to a user-defined event).

As with ActiveX event callbacks, the recommended pattern is for the callback VI to do just one thing: package the event data and fire a LabVIEW user-defined event (or write to a queue), leaving the actual handling to the main program's Event Structure. The callback VI runs on the .NET object's event thread, so do not perform time-consuming work or pop up dialogs inside it, or you will block whoever raised the event. When the callback is no longer needed, unregister it and close the reference, so events are not sent to a reference that has already been closed after the object is destroyed.

### Assembly Loading and Versions

- Dependencies must be complete: if a referenced assembly itself depends on other assemblies or on native DLLs, those files generally need to sit in the same directory or be deployed the way that runtime expects; one missing file and loading fails.
- Mind the version: different versions of the same assembly, and builds for different target frameworks, can have exactly the same file name. When deploying, make sure what ships with the program is the version you validated during development, not some other version that happens to exist on the target machine.
- Bitness must match: LabVIEW's bitness determines the process bitness. A purely managed assembly (AnyCPU) can generally load in either 32-bit or 64-bit LabVIEW, but as soon as it calls a native DLL internally, that DLL's bitness must match LabVIEW's — 32-bit LabVIEW cannot load a 64-bit native library, and vice versa.
- Interface types must be mappable: numerics, strings, arrays, and simple classes map fairly directly. If a library's interface makes heavy use of modern API shapes that LabVIEW cannot map directly, rather than forcing it on the block diagram, write a thin C# wrapper that exposes only simple-typed parameters and return values, and call that layer from LabVIEW.

### Limitations in Brief

The current boundaries of the .NET 8 line are: it can only call class libraries on the block diagram, while the front-panel container remains .NET Framework 4.8 / WinForms only; Windows-specific APIs are naturally unavailable on Linux, so check each library's platform support item by item before deploying cross-platform; and which .NET versions a given LabVIEW version supports, and which nodes are available, should be confirmed against NI's official documentation before upgrading either LabVIEW or .NET.

## Remote VI Server Access (VI Server over TCP/IP)

The VI Server's capabilities extend over the TCP/IP protocol, enabling you to control or programmatically call VIs on a remote computer.

To use this, the server computer must be configured in LabVIEW under **Tools -> Options -> VI Server**, in three strict steps:
1. Enable TCP/IP: check TCP/IP and note the specified port (the default is usually 3363).
2. Machine Access: add the client IP addresses or host names allowed to connect to this machine.
3. Exported VIs: this is the step most easily forgotten. For security, explicitly specify which VIs may be called remotely (you can use * to allow all of them, but in real projects it is strongly recommended to list only specific interface VIs).

The security issue here must be emphasized. VI Server over TCP/IP is a protocol designed long ago for trusted local networks, with no modern authentication or encryption: the machine-access allowlist admits connections by IP address or host name, which proves nothing about the caller's identity, and the traffic itself is not encrypted. Any machine that can reach this port from an allowlisted address can call the exported VIs. Therefore:

- Add only the exact client addresses you need to the machine-access allowlist; do not allow a whole subnet for convenience;
- List only the interface VIs you truly intend to expose as exported VIs; never use * to allow all VIs;
- Do not expose the VI Server port to untrusted networks, and never directly to the public internet; cross-network access belongs behind a firewall or over a VPN;
- When you need to offer a service across languages or networks, prefer the Web Services approach below, with authentication and encryption, rather than opening up the VI Server port.

Let's look at an example. The block diagram below is designed to run on a remote computer and retrieve its operating system metadata:

![Block Diagram of a VI on a Remote Computer](../../../../docs/images/image441.png "Remote Computer's VI Block Diagram")

From the controlling computer, we can invoke this remote VI and read its output. The G code is identical to a local dynamic subVI call, except that we first call **Open Application Reference** to establish a connection to the remote machine's IP address and port before opening the VI reference:

![Block Diagram for Dynamically Calling a VI on Another Computer](../../../../docs/images/image442.png "Dynamically Calling a VI on Another Computer")

## Web Services and Choosing a Network Protocol

When a LabVIEW program needs to communicate with the outside world, first distinguish two scenarios: high-speed data streams between LabVIEW nodes, and API calls across languages and devices. The right choice is completely different for each.

| Option | Best for | Notes |
| --- | --- | --- |
| Network Streams | LabVIEW to LabVIEW | A point-to-point channel oriented toward data streams, suited to continuously transferring waveforms, arrays, and similar data; both ends must be LabVIEW |
| LabVIEW Web Services | Cross-language APIs | Publish HTTP endpoints from LabVIEW and exchange REST-style requests and JSON data with Python, web front ends, or other languages; can be offered externally with HTTPS and authentication |
| gRPC | Cross-language, strongly typed interfaces | Interface definition files constrain the data structures on both sides, and streaming calls are supported; on the LabVIEW side this is usually accessed through open-source or third-party implementations rather than built-in palette features, so assess the maintenance situation before choosing it |
| MQTT | Device telemetry, publish/subscribe | A lightweight messaging protocol that distributes messages through a broker, suited to large numbers of devices reporting status; on the LabVIEW side, third-party toolkits are typically used |
| OPC UA | Industrial interoperability | The data-modeling and interoperability standard of the industrial control world, commonly used to connect with PLCs, SCADA systems, and the like; requires the corresponding toolkit and licensing |
| SystemLink | Fleet and data management | NI's system and data management platform; it solves data aggregation, monitoring, and management across many devices, and is not a general-purpose remote-call channel |

In short: if both ends are LabVIEW and what you are sending is a continuous data stream, use Network Streams; if you need to offer an interface to other languages or a web front end, publish a REST API with LabVIEW Web Services; for industrial systems look at OPC UA, for device telemetry at MQTT, and for managing many devices at SystemLink. gRPC suits cross-language scenarios with strict interface contracts, provided you accept that the LabVIEW side depends on a third-party implementation.

One easily confused product needs clarifying here: G Web Development Software builds web user interfaces in G that run in the browser. Its last feature release was 2022 Q3, and it moves to Limited Support on 2027-12-01. NI's recommendation is to write the front end with a text-based web framework and communicate with the LabVIEW back end through LabVIEW Web Services. That is, the web UI is written with mainstream web technology, while LabVIEW handles measurement and control and provides data and interfaces as web services — this is the recommended combination today. Do not confuse G Web Development Software with LabVIEW Web Services: the former is a tool for writing browser-side interfaces, the latter is LabVIEW's ability to publish HTTP endpoints.

## The ActiveX / COM Interface (Legacy Windows Interoperation)

LabVIEW also runs as an ActiveX / COM server on Windows. This lets external programming languages that support COM "remote-control" LabVIEW: opening VIs, passing parameters, running them, and retrieving results. This is a legacy interoperation mechanism on Windows: it is available only on Windows, the caller's bitness must match LabVIEW's, and new projects should prefer .NET or Web Services, choosing ActiveX/COM only when maintaining old systems or when the caller itself lives in the COM ecosystem (such as Office automation).

Below is an example script written in VBScript. Save it as a local `.vbs` file and double-click it, and it will launch LabVIEW on Windows, open the specified VI, and run it:

```vb
Set lvapp = CreateObject ("LabVIEW.Application")
Set vi = lvapp.GetVIReference ("C:\temp\test.vi")
vi.FPWinOpen = True
vi.Run
```

Note:

- Retired from web browsers: developers once embedded such code in HTML for IE to call. IE was retired in June 2022, and this practice is completely dead in modern IT environments, as well as extremely dangerous. The sandboxes of modern browsers (Chrome, Edge, Firefox) strictly forbid web page scripts from calling local ActiveX/COM components.
- Mainstream use today: LabVIEW's ActiveX/COM interface is now used mainly for local cross-language automated testing. For example, an algorithm engineer using Python (with the win32com library), or a test engineer writing a top-level test sequence in C#, can silently call hardware-driver VIs written in LabVIEW in the background through this interface.
