The FileOperationBase abstract class serves as the parent of most file operations, and inherits from the [[Icod.Wod.File.FileBase]] abstract class and [[Icod.Wod.IStep]] interface.  The instance describes either the file(s) of interest, in the case of unary operations such as [[Icod.Wod.File.DeleteFile]], or the source file(s) in the case of binary operations, such as [[Icod.Wod.File.GzipFile]].

## See Also
* [[Icod.Wod.File.DeleteFile]]
* [[Icod.Wod.File.ExecuteFile]]
* [[Icod.Wod.File.ExistsFile]]
* [[Icod.Wod.File.MkDir]]
* [[Icod.Wod.File.RmDir]]
* [[Icod.Wod.File.TouchFile]]
* [[Icod.Wod.File.BinaryFileOperationBase]]
* [[Icod.Wod.File.ZipOperationBase]]
* [[Icod.Wod.File.FileBase]]
* [[Icod.Wod.IStep]]
* [[List of File Operations]]