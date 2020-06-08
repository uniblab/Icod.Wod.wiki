The DeflateFile class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic to compress or decompress the specified file(s) to the Destination, using the deflate algorithm.  Optionally it can also delete the source file(s) after compressing/decompresing.

## Properties
### Delete
A Boolean that indicates if the source file should be deleted after being compressed/decompressed to the Destintion.  If `true` the file is deleted; otherwise the original source file remains.

### CompressionMode
A value defined by the System.IO.Compression.CompressionMode enumeration indicating if the specified file(s) should be Compressed (`Compress`) or Decompressed (`Decompress`).  The default value is `Decompress`.

## See Also
* [[Icod.Wod.File.BinaryFileOperationBase]]
* [[Icod.Wod.File.GzipFile]]
* https://tools.ietf.org/html/rfc1951