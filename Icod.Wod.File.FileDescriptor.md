# Icod.Wod.File.FileDescriptor
The FileDescriptor abstract class implements the [[Icod.Wod.File.IFile|IFile]] interface and offers fundamental helper-operations for the successor implementations.

## Methods
### GetFileHandler
Each sort of path requires specific handling logic, which are implementations of the [[Icod.Wod.File.FileHandlerBase|FileHandlerBase]] abstract class.  This method parses the Path property and dispatches the correct handler.

### GetFileName
Used to create/retrieve the Name component when outputting files.

### GetFilePathName
Used to create/retrieve the full pathname when outputting files.

## See Also
* [[Icod.Wod.File.FileBase]]
* [[Icod.Wod.File.SshKeyFileDescriptor]]
* [[Icod.Wod.File.FileHandlerBase]]