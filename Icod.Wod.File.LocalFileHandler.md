The LocalFileHandler implements all operations defined in the Icod.Wod.File.FileHandlerBase abstract base class for "local files", files for which there is an existing file system driver defined and loaded.

== Inheritance ==
* Icod.Wod.File.LocalFileHandler
** [[Icod.Wod.File.FileHandlerBase]]

== Properties ==
=== PathSeparator ===
A System.Char reporting the path separator of the current environment.  The LocalFileHandler implementation simply reports the System.IO.Path.PathSeparator value.

== See Also ==
[[Icod.Wod.File.FileHandlerBase]]
[[Icod.Wod.File.RemoteFileHandlerBase]]
[[List of Supported File Handlers]]
[[List of File Operations]]