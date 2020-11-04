The BinaryFileOperationBase abstract class defines binary file operations; that is to say those with a notion of "source" and "destintion" or "output", such as [[Icod.Wod.File.CopyFile]] or [[Icod.Wod.File.DeflateFile]].  The instance itself defines the "source", and output is specified by the Destination property.

== Inheritance ==
* Icod.Wod.File.BinaryFileOperationBase
** [[Icod.Wod.File.FileOperationBase]]
*** [[Icod.Wod.File.FileDescriptor]]
**** [[Icod.Wod.File.IFile]]
*** [[Icod.Wod.File.IStep]]

== Properties ==
=== Destination ===
A [[Icod.Wod.File.FileDescriptor]] instance.

== See Also ==
* [[Icod.Wod.File.AppendFile]]
* [[Icod.Wod.File.CopyFile]]
* [[Icod.Wod.File.DeflateFile]]
* [[Icod.Wod.File.GzipFile]]
* [[Icod.Wod.File.JsonToXml]]
* [[Icod.Wod.File.PrefixFile]]
* [[Icod.Wod.File.PruneFile]]
* [[Icod.Wod.File.RebaseFile]]
* [[Icod.Wod.File.RenameFile]]
* [[Icod.Wod.File.XmlToJson]]
* [[Icod.Wod.File.XmlTransformFile]]
* [[Icod.Wod.File.FileOrDirectoryListerBase]]
* [[Icod.Wod.File.CountBinaryFileOperationBase]]
* [[Icod.Wod.File.FileOperationBase]]
* [[List of File Operations]]