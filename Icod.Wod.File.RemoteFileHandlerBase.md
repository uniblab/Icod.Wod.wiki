The RemoteFileHandlerBase abstract class exists to assist operations against what are considered "remote files".  "Remote files" would be files which exist on other systems but are not accessed via an established file system driver but instead require a specific client, such as files accessed via Ftp.

== Inheritance ==
* Icod.Wod.File.RemoteFileHandlerBase
** [[Icod.Wod.File.FileHandlerBase]]

== Properties ==
=== PathSeparator ===
A System.Char reporting the path separator of the current environment.  This always returns the forward slash, <code>/</code>.

== See Also ==
[[Icod.Wod.File.FileHandlerBase]]
[[Icod.Wod.File.FtpFileHandler]]
[[Icod.Wod.File.HttpFileHandler]]
[[Icod.Wod.File.SftpFileHandler]]
[[List of Supported File Handlers]]
[[List of File Operations]]