The FileOperationBase abstract class serves as the parent of most file operations, and inherits from the [[Icod.Wod.File.FileBase]] abstract class and [[Icod.Wod.IStep]] interface.  The instance describes either the file(s) of interest, in the case of unary operations such as [[DeleteFile]], or the source file(s) in the case of binary operations, such as [[GzipFile]].

## See Also
* [[DeleteFile]]
* [[ExecuteFile]]
* [[ExistsFile]]
* [[MkDir]]
* [[RmDir]]
* [[TouchFile]]
* [[Icod.Wod.File.BinaryFileOperationBase]]
* [[Icod.Wod.File.ZipOperationBase]]
* [[Icod.Wod.File.FileBase]]
* [[Icod.Wod.IStep]]