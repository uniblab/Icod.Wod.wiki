The BinaryFileOperationBase abstract class defines binary file operations; that is to say those with a notion of "source" and "destintion" or "output", such as [[CopyFile]] or [[DeflateFile]].  The instance itself defines the "source", and output is specified by the Destination property.

## Properties
### Destination
An [[Icod.Wod.File.FileDescriptor]] specifying the destination of output file(s).


## See Also
* [[AppendFile]]
* [[CopyFile]]
* [[DeflateFile]]
* [[GzipFile]]
* [[JsonToXml]]
* [[PrefixFile]]
* [[PruneFile]]
* [[RebaseFile]]
* [[RenameFile]]
* [[XmlToJson]]
* [[XmlTransformFile]]
* [[Icod.Wod.File.FileOrDirectoryListerBase]]
* [[Icod.Wod.File.CountBinaryFileOperationBase]]
* [[Icod.Wod.File.FileOperationBase]]