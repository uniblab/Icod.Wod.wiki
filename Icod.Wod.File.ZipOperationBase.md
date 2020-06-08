The ZipOperationBase abstract class implements the [[Icod.Wod.File.FileOperationBase]] class to encapsulate all the functionality necessary to work with Zip archives as structured objects rather than base files.  Zip archives can contain multiple files, and in multiple formats, where as [[GzipFile]] and [[DeflateFile]] operations can only work with a single file.

Fundamentally a Zip archive is similar to a hybrid between a file and a directory, in that one can work with the archive itself as an atomic file, but one can also add or remove files to and from it.

See Also
* [[AddZip]]
* [[MkZip]]
* [[RmZip]]
* [[TouchZip]]
* [[Icod.Wod.File.BinaryZipOperationBase]]
* [[Icod.Wod.File.FileOperationBase]]