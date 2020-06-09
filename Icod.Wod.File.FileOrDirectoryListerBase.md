The FileOrDirectoryListerBase abstract class defines the concept of listing the contents of a specified directory and recording the names of the files or subdirectories in Destination as a text file.  The output file, Destination, is encoded as a Comma-Separated Value file.

Destination will not have a header row.


## Properties
### TruncateEntryName
A Boolean indicating if the full pathname or only the name should be recorded in the output Destination.  If `true`, only the file name will be recorded; otherwise the file pathname will be recorded.


## See Also
* [[Icod.Wod.File.List]]
* [[Icod.Wod.File.ListFile]]
* [[Icod.Wod.File.ListDirectory]]
* [[Icod.Wod.File.BinaryFileOperationBase]]
* [[List of File Operations]]
* https://tools.ietf.org/html/rfc4180