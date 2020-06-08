The AppendFile class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic to append the specified file to the Destination.  Optionally it can also delete the source file after the appendage.

## Properties
### Move
A Boolean that indicates if the source file should be deleted after being appended to the Destintion.  If `true` the file is deleted; otherwise the original source file remains.

## See Also
* [[Icod.Wod.File.BinaryFileOperationBase]]
* [[Icod.Wod.File.CopyFile]]