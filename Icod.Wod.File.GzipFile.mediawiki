The GzipFile class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic to compress or decompress the specified file(s) to the Destination, using the gzip algorithm.  Optionally it can also delete the source file(s) after compressing/decompresing.

== Inheritance ==
* Icod.Wod.File.GzipFile
** [[Icod.Wod.File.BinaryFileOperationBase]]
*** [[Icod.Wod.File.FileOperationBase]]
**** [[Icod.Wod.File.FileDescriptor]]
***** [[Icod.Wod.File.IFile]]
**** [[Icod.Wod.File.IStep]]

== Properties ==
=== Delete ===
A Boolean that indicates if the source file should be deleted after being compressed/decompressed to the Destintion.  If <code>true</code> the file is deleted; otherwise the original source file remains.  The default value is <code>false</code>.

=== CompressionMode ===
A value defined by the System.IO.Compression.CompressionMode enumeration indicating if the specified file(s) should be Compressed (<code>Compress</code>) or Decompressed (<code>Decompress</code>).  The default value is <code>Decompress</code>.

== See Also ==
* [[Icod.Wod.File.BinaryFileOperationBase]]
* [[Icod.Wod.File.DeflateFile]]
* https://tools.ietf.org/html/rfc1952