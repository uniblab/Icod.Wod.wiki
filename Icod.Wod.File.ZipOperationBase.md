The ZipOperationBase abstract class implements the [[Icod.Wod.File.FileOperationBase]] class to encapsulate all the functionality necessary to work with Zip archives as structured objects rather than base files.  Zip archives can contain multiple files, and in multiple formats, where as [[GzipFile]] and [[DeflateFile]] operations can only work with a single file.

Fundamentally a Zip archive is similar to a hybrid between a file and a directory, in that one can work with the archive itself as an atomic file, but one can also add or remove files to and from it.

## Properties
### TruncateEntryName
A Boolean indicating if the directory name should be included with the file when it is added to the Zip archive.  If `true`, directory information is removed from the filename when it is removed or listed from the Zip archive.

### Source
An array of one or more [[Icod.Wod.File.FileDescriptor]] instances.


## See Also
* [[Icod.Wod.File.AddZip]]
* [[Icod.Wod.File.MkZip]]
* [[Icod.Wod.File.RmZip]]
* [[Icod.Wod.File.TouchZip]]
* [[Icod.Wod.File.BinaryZipOperationBase]]
* [[Icod.Wod.File.FileOperationBase]]
* [[Icod.Wod.File.FileDescriptor]]
* [[List of File Operations]]