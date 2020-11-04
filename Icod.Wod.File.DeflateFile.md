The DeflateFile class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic to compress or decompress the specified file(s) to the Destination, using the deflate algorithm.  Optionally it can also delete the source file(s) after compressing/decompresing.

== Inheritance ==
* Icod.Wod.File.DeflateFile
** [[Icod.Wod.File.BinaryCompressedFileOperationBase]]
*** [[Icod.Wod.File.BinaryFileOperationBase]]
**** [[Icod.Wod.File.FileOperationBase]]
***** [[Icod.Wod.File.FileBase]]
****** [[Icod.Wod.File.FileDescriptor]]
******* [[Icod.Wod.File.IFile]]
***** [[Icod.Wod.IStep]]

== See Also ==
* [[Icod.Wod.File.BinaryCompressedFileOperationBase]]
* [[Icod.Wod.File.GzipFile]]
* [https://tools.ietf.org/html/rfc1951]