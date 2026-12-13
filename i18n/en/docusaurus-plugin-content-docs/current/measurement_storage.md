# Data Storage

## Text vs. Binary File Storage

In test and measurement applications, choosing how to serialize and store data is a critical design decision. The choice generally lies between text-based formats and binary formats.

Text-based files (such as TXT, CSV, XML, and JSON) are human-readable, making them easy to inspect and debug, but they are relatively slow to parse and consume more disk space. Binary files are not human-readable but offer high read/write throughput and compact file sizes.

For configuration data or low-volume test reports, text files are ideal. For high-speed streaming data (such as acquired raw signals), binary formats are preferred.

Wherever possible, you should use standard file formats natively supported by LabVIEW to speed up development. LabVIEW provides a comprehensive set of file operations in the **Programming >> File I/O** palette.


## Text Files

The three common structured text formats are INI, XML, and JSON, and they have distinct roles: INI for simple configuration, XML and JSON for hierarchical structure, with JSON the first choice for new programs (details below). Start with INI.

**INI files** use a simple key-value structure categorized under sections. They are lightweight and ideal for saving application preferences, Front Panel control positions, or user-selected defaults. While Windows applications historically used the registry for this purpose, INI files are preferred for cross-platform portability.

However, INI files struggle with deeply nested or hierarchical data structures. For example, if you need to represent a factory hierarchy (e.g., Company $\rightarrow$ Factory $\rightarrow$ Department $\rightarrow$ Production Line $\rightarrow$ Product Serial Numbers), the **XML** or **JSON** format is far more suitable.

XML's drawbacks are verbosity and bulk, and in LabVIEW you either walk its nodes with the XML parsing functions or flatten/unflatten whole clusters, neither as easy to debug as JSON. XML's role today is exchanging data with existing systems that require it; for new designs it is rarely the first choice.

Current LabVIEW has complete built-in JSON support. JSON expresses the same nested structures more compactly and readably, and a single **Flatten to JSON** node converts a cluster or array to a string for saving, with **Unflatten From JSON** to read it back. If your test data will interact with web systems or analysis scripts in Python or C++, JSON is the de facto standard.

Remember the division of labor this way: **INI for simple configuration** (dozens to hundreds of key-values, human-editable, forgiving), **JSON for structured configuration and data exchange** (nested structures, cross-language), **XML only when the other side requires it**. One general principle: configuration files should stay human-readable and version-control friendly — a configuration whose changes show up in a text diff is far easier to troubleshoot than a binary one.


## Binary Files and TDMS

For high-performance signal storage, LabVIEW features a specialized binary file format called **Technical Data Management Streaming (TDMS)**. The TDMS format is optimized for streaming data to disk at high speeds, and it supports structured metadata (Channel Groups and Channels) to keep data organized. 

You do not need to understand the underlying binary byte structure of TDMS; LabVIEW provides a high-level **TDM Streaming** API under **Programming >> File I/O >> TDM Streaming**. Primitives like **TDMS Open**, **TDMS Write**, **TDMS Read**, and **TDMS Close** make saving structured measurement data trivial.

### The TDMS Data Model: Files, Groups, Channels, and Properties

TDMS deserves a closer look because it is the default streaming format in the NI ecosystem; FlexLogger and DAQmx direct logging (below) both produce it. Its logical structure has three levels:

- **File**: one .tdms file, with file-level properties (test name, operator, start time).
- **Group**: a grouping inside the file, such as "Raw Data," "Decimated Thumbnail," or "Results," with group-level properties.
- **Channel**: one data series inside a group, such as "ai0 Voltage," with channel-level properties. Channels in a group are usually equal in length and share a sample rate, like columns of a table.

Every level can carry **properties** — name-value pairs. The most important channel properties are `wf_increment` (the sample interval dt) and `wf_start_time`, which viewing software uses to reconstruct the time axis; writing waveform data with TDMS Write creates them automatically. Give your own properties meaningful names — `sensor_serial`, `calibration_date`, `unit` — because six months later they are the data's documentation. Property values are strings, numbers, or timestamps; do not stuff bulk data into them.

The functions live on the **Programming >> File I/O >> TDM Streaming** palette: TDMS Open (path plus operation mode such as create, open, or read-only), TDMS Write (write by group and channel name; groups and channels are created if missing), TDMS Read, TDMS Set Properties / Get Properties, and TDMS Close. The typical streaming pattern is: Open once at the start, Write each acquired block as it arrives (appending to the same channels), Close at the end. Do not Open and Close around every block; it is slow and risks corrupting the file.

Two practical details:

- **The .tdms_index file**: writing TDMS also produces a companion .tdms_index file recording where each data segment lives, so opening the file does not require scanning all the data. It is regenerable: delete it and LabVIEW rebuilds it on next open (slow for large files). When copying or archiving, take both files together; the .tdms alone is still readable, just slower to open the first time. The .tdms_index alone is useless — it contains no data.
- **Fragmentation and defragmenting**: TDMS is an append-only format. Interleaving many small appends across groups and channels creates many small internal segments (fragments), inflating file size and slowing reads. Avoid it by writing in a regular rhythm: sizable blocks, all channels together in each Write. An already-fragmented file can be compacted with the TDMS Defragment function (effectively a rewrite); doing so before archiving is a good habit. A rough test for whether it is needed: if the file is much larger than "sample count times bytes per sample" suggests, it is probably fragmented.

### Logging Directly from DAQmx to TDMS

If the data comes from DAQmx in the first place, there is an even simpler path: the DAQmx Configure Logging function. Wire in the task, a file path, and a logging mode, and once the task starts the driver streams acquired data straight into a TDMS file without passing through your Read loop. The two modes are Log Only (record without reading; lowest CPU cost, suited to long unattended logging) and Log and Read (record and read simultaneously; for when you also need live display or decisions, with the read data matching the file).

The trade-off: you skip writing your own saving loop and cannot lose data to slow processing (the driver writes directly), but flexibility is limited — what gets recorded is the raw channel data. Storing processed results, starting and stopping recording on conditions, or customizing the group/channel structure still calls for TDMS Write in your own code. A common combination is Configure Logging as the safety net for raw data, with processed results written separately to another TDMS file or a database. Configure logging before Start Task, and make sure the target directory already exists.

### Choosing Between CSV, Parquet, HDF5, and MDF4

Beyond TDMS, data exchange brings several other formats. They are not substitutes for one another; choose by purpose:

| Format | Form | Strengths | Weaknesses | Fits |
|---|---|---|---|---|
| CSV | Text table | Opens everywhere: Excel, Python, any tool | Large, slow, no metadata, float precision limited by text digits | Small deliverables, result tables for non-technical readers |
| TDMS | Binary, file/group/channel/properties | Fast streaming appends, complete metadata, native to NI tools | Limited support outside the NI ecosystem (third-party readers such as Python's nptdms exist) | Archiving raw data acquired in LabVIEW |
| HDF5 | Binary, hierarchical datasets | Broad scientific ecosystem (Python h5py, MATLAB), compression, chunked random access | Weak native LabVIEW support (third-party libraries); streaming appends less natural than TDMS | Exchanging large arrays with the research ecosystem, simulation data |
| Parquet | Binary, columnar | High columnar compression; native to big-data analysis (pandas, Spark) | Built for analysis, not streaming recording; from LabVIEW you go through Python or similar | Offline analysis of large historical datasets, data lakes |
| MDF4 (.mf4) | Binary, automotive measurement format | The automotive electronics standard (CANape, INCA), complete channel/event model | Third-party libraries from LabVIEW; pointless outside that industry | ECU calibration and vehicle test data exchange |

One-sentence rule: **archive acquisition data as TDMS, and exchange in whatever the other side uses** — CSV for Excel users, Parquet or HDF5 for Python data analysis, MDF4 for the automotive world. Do not keep the only copy of raw data in an outside-ecosystem format for the sake of fashion; conversion can happen any time, lost raw data cannot be recovered.

### DIAdem and DataFinder

Once data files accumulate, the problem shifts from "how to store" to "how to find." NI's DIAdem is offline viewing and analysis software for measurement data, good at opening large TDMS files, plotting quickly, doing channel math, and producing reports; DataFinder is the indexing service behind it, indexing properties across many TDMS files so you can search by operator, date, or serial number. Both sit downstream of LabVIEW: LabVIEW acquires and processes online, DIAdem/DataFinder handle after-the-fact searching and analysis. With few files you will not need them; just know where they fit.

Sometimes you may need to save the current state or values of Front Panel controls manually during a run. LabVIEW historically offered a built-in Front Panel data logging feature (**Operate >> Data Logging >> Log...**) that snapshots panel states into a binary file. In professional development, avoid it: the log format is bound to the exact control structure of that front panel, so adding or removing a single button in a later version makes all previously logged files unreadable due to data-structure mismatch. Even for ad-hoc saving, capture the save command in an Event Structure, extract the values that matter, and append them to a TDMS file or write them with Write to Binary File. Data storage must live independently of the UI.


## Databases

For enterprise data management, the **LabVIEW Database Connectivity Toolkit** (now included with LabVIEW Professional rather than sold separately) provides VIs to execute SQL queries and interface with relational databases (e.g., SQL Server, MySQL, Oracle, or Access) directly from G, over ODBC/ADO-style interfaces.

Besides server databases, LabVIEW developers often use SQLite: the whole database engine and its data live in a single local file, with no server to configure, yet full SQL querying is available — a good fit for storing relational data in small-to-medium standalone test systems. Note that NI's toolkit does not provide SQLite support directly; the community uses third-party libraries (such as the LabVIEW SQLite Library) wrapping the sqlite3 DLL. Before adopting one, check two things: whether its license permits your use (commercial, redistribution), and whether it is still maintained and matches your LabVIEW bitness (32- vs 64-bit). SQLite itself is public domain, so licensing is usually painless, but each wrapper library has its own terms — do not assume.

Databases excel at managing relational, tabular data and performing complex queries. However, raw, high-speed time-series signals rarely benefit from database storage, as you seldom query individual points inside a waveform. It is usually more efficient to save raw waveforms as TDMS files on disk and store metadata (e.g., test timestamp, operator name, UUT serial number, and file path) in the database.


## Report Generation

Once a test concludes, you typically need to generate a formal test report. LabVIEW supports basic HTML and text reporting natively. With the **LabVIEW Report Generation Toolkit for Microsoft Office** (now included with LabVIEW Professional), you can generate native Word and Excel reports programmatically.

One warning deserves emphasis: the toolkit works through Windows ActiveX/COM automation, which means the end user's computer must have a compatible desktop installation of Microsoft Office. If the customer machine has only a cut-down Office, an alternative suite, or no office software at all, report generation will error out. The Office 365 (Microsoft 365) era has not removed this constraint; it has made it subtler. The desktop apps in a Microsoft 365 subscription can still be driven through COM, but web-only Office cannot, nor can newer apps that expose no COM interface, and a bitness mismatch between Office (32- vs 64-bit) and your program causes failures too. Test on an Office setup identical to the customer's before delivery; passing on your development machine proves nothing about theirs.

If you cannot control the user's software environment, drop the Word/Excel ActiveX approach: generate cross-platform HTML reports, or use a dependency-free third-party toolkit to produce PDF directly. The program will be considerably more robust.

Generating complex layouts programmatically from scratch can be tedious and require extensive G code. A best practice is to design a **Report Template** in Word or Excel first, leaving named placeholders or bookmarks where dynamic results should go. Your LabVIEW code then only needs to open the template, find the bookmarks, insert the dynamic test data and pass/fail verdicts, and save or print the document. This hybrid approach drastically reduces development time.