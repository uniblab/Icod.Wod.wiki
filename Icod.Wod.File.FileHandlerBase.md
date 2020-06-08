# Icod.Wod.File.FileHandlerBase
The FileHandlerBase abstract class represents the fundamental operations which can be done to a file or directory, regardless of underlying file system or transport.  Not all file systems or transports support all operations.  For example, Https has no notion of "create a directory".
This is always used in conjunction with an [[Icod.Wod.File.FileDescriptor]] instance.

## Properties
### PathSeparator
This System.Char value specifies the character to be used when parsing and generating paths.  Most systems use the forward-slash, `/`, but Windows systems use the back-slash, `\`.

### BufferLength
The length, in bytes, of any buffer to use when reading-from or writing-to any files.  The default value is 16384.

## Methods
### PathCombine
Used to generate full pathname values.

### ListFiles
Returns zero or more Icod.Wod.File.FileEntry instances describing file objects matching the Path, Name, RegexPattern, and SearchOption criteria specified by a related [[Icod.Wod.File.FileDescriptor]] instance.

### ListDirectories
Returns zero or more Icod.Wod.File.FileEntry instances describing directory objects matching the Path, Name, RegexPattern, and SearchOption criteria specified by a related [[Icod.Wod.File.FileDescriptor]] instance.

### List
Returns zero or more Icod.Wod.File.FileEntry instances describing file and directory objects matching the Path, Name, RegexPattern, and SearchOption criteria specified by a related [[Icod.Wod.File.FileDescriptor]] instance.

### OpenReader
Attempts to open a file stream for the specified file in read-only mode.

### Overwrite
Attempts to open a file stream for the specified file in write-mode, with the file pointer set to the beginning of the file.  Attempts to create the file if it is not present.

### Append
Attempts to open a file stream for the specified file in write-mode, with the file pointer set to the end of the file.

### Write
Handles the actual work requested by the above Overwrite and Append methods.

## See Also
* [[Icod.Wod.File.FileDescriptor]]
* [[Icod.Wod.File.FileEntry]]
* [[List of File Operations]]
* [[List of Supported File Handlers]]