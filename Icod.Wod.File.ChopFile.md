The ChopFile class implements of the [[Icod.Wod.File.FileOperationBase]] abstract class, containing logic to rewrite a file via the appropriate [[Icod.Wod.File.FileHandlerBase]], but skipping over the specified number of lines at the beginning of the file or the end of the file.


== Properties ==
=== CodePage ===
A string containing either the name of the code page (ex, `us-ascii`) or the number of the code page (ex, `437`). The default value is `windows-1252`.
=== Head ===
The number of lines at the beginning to skip over.
=== Tail ===
The number of lines at the end of the file to omit.
=== RecordSeparator ===
A string specifying the line-ending token.  The default value is CR-LF pair (`\r\n` or `#10;#13;`).

== Methods ==
=== GetCodePage ===
Returns the System.Text.Encoding value associated with the specified CodePage property.

== See Also ==
* [[Icod.Wod.File.RmDir]]
* [[Icod.Wod.File.RmZip]]
* [[Icod.Wod.File.RenameFile]]
* [[Icod.Wod.File.FileOperationBase]]
* [[List of File Operations]]