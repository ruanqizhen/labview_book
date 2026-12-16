# File I/O

## Understanding Binary and Text Files

In LabVIEW, the primary file reading and writing functions are located in the **Programming -> File I/O** palette:

![File I/O Function Palette](../../../../docs/images_2/z168.png "File I/O Function Palette")

This palette offers functions for handling various file types, which are primarily categorized by how data is organized inside them. However, if we disregard formatting and focus only on the raw content, all files can be classified into two fundamental types: binary files and text files.

- **Binary Files**: Each byte of data is represented as an unsigned 8-bit integer (U8), ranging from 0 to 255. In these files, a byte does not necessarily represent a single number; it could represent a portion of a float, an image pixel, or a custom cluster. When opened in a text editor, binary files display as incomprehensible gibberish.
- **Text Files**: The bytes inside the file correspond to ASCII or UTF-8 binary values of human-readable characters, such as letters, numbers, punctuation, spaces, and line breaks. These files can be opened and read directly in any text editor.

Strictly speaking, text files are a subset of binary files in a broader sense since they are also stored as sequences of binary bits on disk. However, in practice, we draw a clear distinction between raw binary (non-text) files and text files.

Binary files write raw data directly from memory to the hard drive, minimizing storage size. Because they contain variable-length datatypes packed together, you must know the exact file layout to read them correctly. They can only be read and written using matching program logic. In contrast, text files store data as human-readable strings, making them easy to inspect and edit manually.

For example, consider the number `38749.928398387799`. In a binary file, it occupies exactly 8 bytes as a double-precision float (or 4 bytes as a single-precision float). In a text file, it requires at least 18 bytes (one byte per digit and character). Once you add delimiters (like commas or tabs) and metadata, text files often consume several times more space than binary files.

Because binary files are smaller, they are much faster to read and write. In addition, since computers store data in binary format in memory, writing to a binary file requires no data conversion. Storing the same data in a text file requires converting numbers to strings first, which adds significant CPU overhead and slows down file operations.

> [!TIP]
> Use binary files for performance and storage efficiency, and text files for readability and ease of sharing. If storage efficiency is your highest priority, you can compress files using LabVIEW's zip functions. Some file formats choose a hybrid approach, storing the raw signal data in binary and the metadata (such as channel names, timestamps, and operator names) in human-readable text.


### Reading and Writing Binary Files

Binary files can store any datatype, including arrays and clusters. However, because binary files do not contain datatype metadata, you must keep track of the exact datatypes and sequence in which data is written. When reading the file back, you must read the data using the exact same datatypes and order. If you receive a binary file from someone else without its format specification, it is almost impossible to decode the information.

Here is a typical block diagram for writing a binary file, which writes 10 integers in a loop:

![Writing Binary File](../../../../docs/images_2/z169.png "Writing Binary File")

The program starts with the `Open/Create/Replace File` function. If no file path is wired, the function opens a file selection dialog box during execution. 

The function supports several operations via its **operation** parameter:
- **Open**: Opens an existing file. If the file does not exist, it returns an error.
- **Create**: Creates a new file. If the file already exists, it returns an error.
- **Replace**: Replaces an existing file, overwriting its contents.
- **Open or Create**: Opens the file if it exists, or creates a new one if it does not.
- **Replace or Create**: Overwrites the file if it exists, or creates a new one if it does not. (Used in our example).

You can also specify the **access** permissions: *read-only*, *write-only*, or *read/write*. Restricting access to *read-only* for files that should not be modified is a good practice to prevent accidental writes.

The function outputs a **File Refnum** (file handle) representing the opened file. This refnum is passed to subsequent read, write, and close operations.

The `Write Binary File` function takes whatever is wired to its **data** input and writes it to disk. Although the input terminal is a generic Variant, it accepts almost any datatype. In our loop, we write 10 integers (0 to 9) sequentially. The **byte order** parameter determines the endianness of the written data. For example, a 32-bit integer (I32) consists of 4 bytes. 
- **Little Endian**: Stores the least significant byte in the lowest memory address (common in modern x86/x64 CPUs).
- **Big Endian**: Stores the most significant byte in the lowest memory address (common in network protocols).

Either setting works; you must simply ensure that you use the same byte order for both reading and writing.

Finally, you must close the file refnum using `Close File`. To optimize disk access, file writes are buffered in memory. Closing the file flushes this buffer and ensures all data is written to disk.

If you attempt to open the resulting binary file in a text editor (like Notepad), you will see unreadable characters:

![Viewing a Binary File](../../../../docs/images_2/z170.png "Viewing a Binary File")

To retrieve the data, you must write a program to read it back:

![Reading a Binary File](../../../../docs/images_2/z171.png "Reading a Binary File")

In this program, we use the **File Dialog** [Express VI](measurement_express_vi) to select the file. Express VIs open a configuration dialog when placed on the block diagram or double-clicked:

![Configuring the File Dialog](../../../../docs/images_2/z172.png "Configuring the File Dialog")

In the configuration dialog, we set it to select a single, existing file. We also configure the file pattern to filter for `.data` files, set the initial path to `/tmp`, and set the prompt message.

When the program runs, it opens a file browser:

![File Selection Dialog](../../../../docs/images_2/z173.png "File Selection Dialog")

If the user clicks **Cancel** in the file browser, the program should bypass the subsequent read steps. The program checks the **cancelled** Boolean output of the Express VI and exits if it is True.

The `Read Binary File` function must be configured to read the correct datatype. Since binary files contain no type metadata, the type input on the read node must match the type used during writing. While we could use a loop to read elements one by one, `Read Binary File` allows you to specify a **count** to read multiple elements at once. Setting count to `10` reads 10 integers in a single operation. Setting it to `-1` reads all remaining data in the file.

Although this example only saves integers, you can write mixed datatypes sequentially (e.g., writing two integers, then three Booleans, and then a cluster). As long as you read them back using the same type sequence, the data will decode correctly.

:::info

Here’s a thought-provoking question: In the earlier binary file writing example, we wrote 10 integers consecutively. What if we altered the program to write an array of 10 integers in one action? Assuming the integer values themselves are identical, would the data written to the binary file by these two methods be the same?

:::


### Reading and Writing Text Files

LabVIEW reads and writes text files using `Write Text File` and `Read Text File`. The following program demonstrates writing a string to a temporary file:

![Writing to a String File](../../../../docs/images_2/z177.png "Writing to a String File")

This program uses `Generate Temporary File Path.vi` to generate a unique temporary file path. This VI does not create the file; it simply returns a path inside the system's temporary directory. Using temporary paths is convenient because the operating system periodically cleans up this directory, preventing test files from cluttering disk space.

If you open the generated file, the content is readable:

![Written String File](../../../../docs/images_2/z178.png "Written String File")

In the second half of the program, we read the data back. Because we did not close and reopen the file between writing and reading, we use the `Set File Position` function to reset the file pointer back to the beginning (`0`). Every read or write operation advances the file pointer by the size of the processed data. To reread written data, or to navigate to a specific byte offset in a large file, you must adjust the file pointer manually.

Text files are often structured as lines. The `Write Text File` function accepts both single strings and arrays of strings (where each element is written as a line). Similarly, `Read Text File` can output lines as an array of strings. Right-click the `Read Text File` function and select **Read Lines** to configure it to parse line breaks. Setting the count to `-1` reads all lines in the file:

![Writing a String Array](../../../../docs/images_2/z180.png "Writing a String Array")

Alternatively, if you read the entire file as a single string, you can parse it into an array of lines using `Delimited String to 1D String Array.vi`. The program below is functionally equivalent to the one above:

![Writing a String Array](../../../../docs/images_2/z179.png "Writing a String Array")

The `Write Text File` and `Read Text File` functions include a **Convert EOL** (End of Line) option in their right-click menus.
- **Windows**: Uses carriage return and line feed (`\r\n` / CR+LF).
- **macOS (Modern) / Linux**: Uses line feed (`\n` / LF).
- **macOS (Legacy, version 9 and earlier)**: Uses carriage return (`\r` / CR).

Most source code files and files downloaded from the web use Linux-style `\n` line breaks. If **Convert EOL** is enabled on Windows, LabVIEW automatically converts line breaks to `\r\n` during writes, and converts them back to `\n` during reads.


### Interchangeable Formats: Binary and Text Files

Since text files are specialized binary files, can we use binary functions to read and write them? For instance, what happens if you write a string using `Write Binary File`?

![Writing a String to a Binary File](../../../../docs/images_2/z174.png "Writing a String to a Binary File")

This program writes the string `"abcdef"` to a binary file. When opened in a text editor, the string is visible, but it is preceded by unreadable characters:

![Writing a String to a Binary File](../../../../docs/images_2/z175.png "Writing a String to a Binary File")

To see what was written, the program reads the file back as an array of U8 integers (where each element represents a single byte):

![Writing a String to a Binary File](../../../../docs/images_2/z176.png "Writing a String to a Binary File")

The output reveals that the file starts with four bytes representing the 32-bit integer `6` (the length of the string), followed by the ASCII bytes for `"abcdef"`. By default, the `Write Binary File` has the **Prepend array or string size** parameter set to True. This helps the `Read Binary File` function know how many bytes to read.

If you want to write a raw text file using binary functions, you must change this parameter to False. Alternatively, you can convert the string to a U8 array and write it:

![Creating a Text File with the Write Binary File Function](../../../../docs/images_2/z181.png "Creating a Text File with the Write Binary File Function")

Similarly, you can use `Write Text File` to generate binary files. In [Strings](data_string), we discussed **flattening** data into a byte stream. Writing flattened data using `Write Text File` produces the exact same file structure as using `Write Binary File`. The two methods below are functionally equivalent:

![Creating a Binary File with the Write Text File Function](../../../../docs/images_2/z182.png "Creating a Binary File with the Write Text File Function")


## Commonly Used File Formats in LabVIEW

While custom binary or text formats offer flexibility, they make data sharing difficult because external users must know your exact layout. To prevent this, developers use standardized file formats.

LabVIEW supports many standard formats on the File I/O palette, such as spreadsheet files, measurement files, configuration (INI) files, TDM/TDMS files, XML, and JSON. These follow the same open-read-write-close pattern, though some combine opening and closing inside the read/write nodes.


### Spreadsheet Files

Spreadsheet files are text files designed to store two-dimensional tabular data. Data points are separated by delimiters:
- **CSV (Comma-Separated Values)**: Uses commas (`,`) to separate columns, typically saving as `.csv`.
- **TSV (Tab-Separated Values)**: Uses tabs (`\t`) to separate columns, typically saving as `.tsv`.

These files are widely used to exchange data between LabVIEW and office applications like Microsoft Excel, Google Sheets, or WPS Office.

Writing a spreadsheet file in LabVIEW is simple:

![Writing to a Spreadsheet File](../../../../docs/images_2/z183.png "Writing to a Spreadsheet File")

Regardless of the input array type, values are formatted as strings before being written. You can configure the formatting string (e.g., `%.3f`) to control precision. See [Strings](data_string) for details.

The resulting file looks like this:

![Writing to a Spreadsheet File](../../../../docs/images_2/z184.png "Writing to a Spreadsheet File")

Consider a sample dataset `weight_height.csv` downloaded from the web:

![weight_height.csv](../../../../docs/images_2/z185.png "weight_height.csv")

This file contains three columns: gender (string), height (float), and weight (float). We can read and parse this file using the following program:

![Reading and Organizing Height and Weight Data](../../../../docs/images_2/image90.png "Reading and Organizing Height and Weight Data")

`Read Spreadsheet File` is a [Polymorphic VI](oop_generic). By default, it supports reading Double (DBL), Integer (I64), or String arrays. Because our file contains mixed data (strings and numbers), reading it as DBL would discard the gender column. Therefore, we read the entire file as a String array, and then manually parse the height and weight columns into numbers.

Because this file uses commas, we must wire a comma (`,`) to the **delimiter** input (which defaults to tab).

The first row containing column headers is discarded, and the numeric columns are plotted on an XY Graph:

![Displaying Height and Weight Data Using an XY Graph Control](../../../../docs/images_2/image92.png "Displaying Height and Weight Data Using an XY Graph Control")

See [Graphical Data Display](data_graph) for more on plotting data.


### Configuration Files (INI)

Configuration files, commonly referred to as INI files, save program settings (such as window positions, user preferences, and lists of recently opened files) so the application can restore its state when restarted. In Windows, LabVIEW's settings are stored in `LabVIEW.ini` in the same directory as `LabVIEW.exe`.

INI files are plain text files divided into sections:

```ini
[LabVIEW]
IconEditor.TextFont="LabVIEW Application"
IconEditor.TextSize=00000009
```

- **Section**: Demarcated by brackets (e.g., `[LabVIEW]`). Section names must be unique within a file.
- **Key-Value Pair**: Located under sections (e.g., `IconEditor.TextFont="LabVIEW Application"`). Keys must be unique within a section. Values can be strings or numbers.
- **Comment**: Lines starting with a semicolon (`;`) are ignored.

```ini
[section_one]
key1=1
key2="some string"

[section_2]
key1=2.5
; This is a comment
;key_five=7.99
```

The INI VIs are polymorphic and support six basic datatypes: Boolean, DBL, I32, Path, String, and U32. Writing to a non-existent section or key automatically creates it. Reading a missing key returns a user-defined default value.

Here is a program that writes data to an INI file:

![Writing to an INI File](../../../../docs/images_2/z187.png "Writing to an INI File")

This program gets the current VI's directory, constructs a path for `test.ini`, and opens it using `Open Configuration Data.vi`. It writes several values, deletes a specific key and section using `Delete Key` and `Delete Section`, and then closes the file using `Close Configuration Data.vi`. 

Data is written to the physical disk only when the file is closed. `Write Key` updates values in memory; if you fail to close the refnum, your changes will be lost.

Running the program generates the following INI file:

![Writing to an INI File](../../../../docs/images_2/z188.png "Writing to an INI File")

The carriage return in key 4's value is encoded as `\0A`. 

You cannot pass complex structures (like arrays or clusters) directly to `Write Key`. To store them, you must convert them to formatted strings. For example, `LabVIEW.ini` stores recent file paths as a single string separated by colons (`:`). You can flatten your data to a string before writing it to the INI file.

Reading from an INI file follows the same logic:

![Reading an INI File](../../../../docs/images_2/z189.png "Reading an INI File")

This program opens `LabVIEW.ini`, retrieves all key names under the `[LabVIEW]` section using `Get Key Names.vi`, and reads their values in a loop. Because we want to read all keys in a single loop, we read them as Strings (since all text data can be read as a string). The output displays the environment settings:

![Reading Partial Data from LabVIEW.ini](../../../../docs/images_2/z190.png "Reading Partial Data from LabVIEW.ini")

Because parsing text-based INI files is slow, they should only be used for small settings files, not for logging large measurement datasets.


### LabVIEW Measurement Files (.lvm, a Legacy Format)

A "measurement file" usually means LabVIEW's own ASCII text format (.lvm), produced by the Write to Measurement File [Express VI](measurement_express_vi). Its appeal is convenience: no need to handle opening, formatting, and closing yourself — wire up the signal, configure the delimiter and time header, and you get a human-readable table. The cost is equally clear: text is bulky and slow, suitable only for short, low-rate recordings or a quick look at the data.

To be clear, .lvm is now a legacy, entry-level convenience, not a modern logging choice. For real data recording, prefer TDMS below (fast, self-describing), or a spreadsheet file when the data must be shared with Excel and similar tools. Seeing .lvm in an old program is unremarkable; do not choose it for a new one.

### TDM and TDMS Files

Text files are bulky and slow; plain binary files lack descriptive information (channel names, units, sample rates, who ran the test). TDMS is NI's answer to that tension: binary data storage with a database-like structure built in — file, groups, channels — with attributes attachable at all three levels.

First, distinguish TDM from TDMS. TDM is the older format and splits data from description: binary data lives in a .tdx file, metadata in an XML .tdm file of the same name, and the pair must be managed together. TDMS (TDM Streaming) merges both into a single .tdms file and is optimized for fast, continuous writing. New programs should always use TDMS; TDM only comes up when maintaining old data.

The TDMS API is on the Programming -> File I/O -> TDM Streaming palette, and the basic flow is the usual open/create, write, read, close. The points that matter:

- **Model**: a file contains groups, a group contains channels. One test run might be a file, temperature and pressure two groups, each sensor a channel. When writing, you simply name the group and channel; there is no table to create in advance.
- **Attributes**: file, group, and channel can each carry custom attributes via TDMS Set Properties — operator name, sensor serial number, units, calibration date. This is what plain binary files cannot do, and it is TDMS's real value: the data and its context are stored together, so the file still explains itself years later.
- **Streaming writes**: TDMS is designed for high-speed streaming to disk; call TDMS Write repeatedly inside the acquisition loop to append. DAQmx can also log acquisition data directly to a TDMS file, removing the need to move the data yourself.
- **Index file**: writing TDMS also produces a companion .tdms_index file. It is only an index — delete it and it is rebuilt on next open, just more slowly the first time. When copying or archiving, the .tdms file itself is essential; the index is optional.
- **Defragmentation**: repeatedly appending to or rewriting the same channel fragments the file internally, inflating its size and slowing reads. TDMS Defragment rewrites it compactly; do it once before long-term archiving, not during acquisition.
- **Reading outside LabVIEW**: TDMS is not readable only by LabVIEW. NI's DIAdem is its native analysis tool, and the Python community's nptdms library reads it. NI has also offered an Excel plug-in, but its version and platform support change often — check NI's current statement before depending on it.

### XML and JSON Files

#### XML

LabVIEW provides Flatten to XML and Unflatten from XML, which convert any LabVIEW data type (clusters, arrays, and so on) to an XML string and back. Mind what these are for: they convert between LabVIEW types, and the XML structure is dictated by the LabVIEW type. They are not a general-purpose XML document generator or parser. If you must read or write someone else's XML format — an instrument's configuration file, say — you will have to build or parse the text against their schema yourself; do not expect Flatten to XML output to match it.

#### JSON

JSON is now the most common structured text format, used for configuration files and web API payloads alike. Since 2013 LabVIEW has natively supported Flatten to JSON and Unflatten from JSON, used much like the XML pair: flatten a cluster to a JSON string, or unflatten JSON into a cluster of a specified type.

Know the limits of the native functions: they are good at converting between a known cluster structure and JSON. Arbitrary JSON whose shape is not known in advance — a third-party web service response, for instance — is awkward, and the type mapping for clusters (variants, timestamps, enums especially) has its share of detail. The community widely uses JKI's JSON library (distributed via VIPM), which uses variants as its intermediate representation and handles arbitrary JSON far more flexibly. If JSON only stores your own configuration, the native functions suffice; to talk to external services, go straight to JKI JSON.

Note also that from LabVIEW 2026 Q3, strings begin to support UTF-8 encoding (control data and captions first), and JSON is UTF-8 text by definition — keep encodings consistent when Chinese text moves in and out of JSON; see the encoding section below.

### Waveform Files

A waveform is a LabVIEW data type that packages a start time, a sample interval, and an array of samples. A "waveform file" is not a separate file format; it is simply the practice of storing waveform data in a file — in TDMS (channels carry the timing information; this is the modern mainstream), or flattened directly with the binary file functions. The rule is simple: long-term storage, channel names and units, data others will analyze — TDMS; intermediate results only your own program reads back — plain binary is fine. Do not invent your own header format for waveform data; TDMS already did that job.

### Text Encoding: UTF-8 and the BOM

Beyond line endings (covered earlier under Convert EOL), text files have an encoding problem. Historically LabVIEW strings followed the operating system's local encoding: GBK on Chinese Windows, UTF-8 on Linux and macOS. Copy a text file containing Chinese between the two and it may garble. From LabVIEW 2026 Q3, UTF-8 string encoding is being introduced (control data and captions first, with a migration tool), but labels, enums, and paths are still not covered, so exchanging text across versions and systems still needs care.

The practical advice is short:

- When exchanging text with external programs (Python, web services, tools in other languages), standardize on UTF-8; it is the de facto standard now.
- Older Windows tools such as Notepad prepend a BOM (the three bytes EF BB BF) when saving UTF-8. LabVIEW does not strip it when reading, so it lands inside your first field — if the first CSV column name refuses to match, check for a BOM first.
- Before parsing a text file someone gave you, confirm its encoding. "It looked fine when I opened it" is not a reliable test; a few garbled characters are easy to miss.

### Writing Files Reliably: Atomic Writes and Versioning

If the program crashes or power fails halfway through writing a file, the target is left half-written — and the previous good copy has already been overwritten. The fix is called an atomic write, and it is simple: write the new content completely to a temporary file in the same directory, close it, then use the Move function to rename it over the target. Renaming within one filesystem is atomic: either the old file is still there, or the new file is complete; there is no in-between state. Configuration and calibration files — files that must not break — should always be written this way.

The other easily missed problem is format evolution: the program is upgraded, the file format changes, and old files must still load. Put a format version number in the file header (or in TDMS/JSON attributes), check it on read, and parse according to that version; when a new program reads an old file, fill new fields with defaults. The format can then evolve version by version instead of orphaning historical data at every change. If you need stronger integrity guarantees, attach a checksum and verify on read — but for most test and measurement programs, atomic writes plus a version number are enough.

## Practice Exercise

1. **Write to File**:
   - Create a new VI in LabVIEW.
   - Use the `Write Text File` function to write a series of numbers or a user-input string to a file.
   - Add a file path control to allow the user to specify the file path and name.
2. **Read from File**:
   - Use the `Read Text File` function to read the contents of the file you just created.
   - Display the read content on the front panel using a string indicator.
3. **Execution**:
   - Run the VI, write data to disk, and verify that the string indicator correctly displays the read text.
