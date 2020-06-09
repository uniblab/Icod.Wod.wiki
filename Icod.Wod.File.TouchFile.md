The TouchFile class implements of the [[Icod.Wod.File.FileOperationBase]] abstract class, containing logic to obtain write access to a file via the appropriate [[Icod.Wod.File.FileHandlerBase]].  The operation creates the specified file if it does not exist; otherwise it opens it for writing and then closes it after writing zero bytes, leaving the file size unchanged but updating (if tracked by the target system) the last access and last write times.

## See Also
* [[Icod.Wod.File.ExistsFile]]
* [[Icod.Wod.File.TouchZip]]
* [[Icod.Wod.File.FileOperationBase]]
* [[List of File Operations]]