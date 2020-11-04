When a file operation is attempted, such as copying a file or removing a directory, the Path property of the corresponding [[Icod.Wod.File.FileDescriptor]] instance is analyzed to determine which particular handler should be invoked.  There are several types supported.

## Supported File Handlers
### http://, https://
These are handled by the [[Icod.Wod.File.HttpFileHandler]] class.  There are many limitations on this handler.  One may not [[Icod.Wod.File.AppendFile]], [[Icod.Wod.File.DeleteFile]], [[Icod.Wod.File.ExecuteFile]], [[Icod.Wod.File.MkDir]], [[Icod.Wod.File.RmDir]], [[Icod.Wod.File.TouchFile]], [[Icod.Wod.File.List]], [[Icod.Wod.File.ListDirectory]], or [[Icod.Wod.File.ListFile]].

### ftp://,  ftps://
These are handled by the [[Icod.Wod.File.FtpFileHandler]] class.  One should beware that only the data channel is encrypted in Ftps.  Ftps does not protect the login credentials; those are still sent over the network in plain-text format on the command channel.  This mode should not be used unless anonymous login is supported.  One may not [[Icod.Wod.File.ExecuteFile]].

### sftp://
This is handled by the [[Icod.Wod.File.SftpFileHandler]] class.  This class uses the very reliable Renci.SshNet library for its implementation, but as a consequence the Renci.SshNet library will expose the full pathname for comparison to the RegexPattern, meaning one must write the RegexPattern expecting the file Name to be at the end of a (possibly) very long string.  If one wanted to match up files named `foo` followed by three digits followed by `.csv`, one should write their RegexPattern along the lines of `/foo(\d{3})\.csv$`.  One may not [[Icod.Wod.File.ExecuteFile]].

### (empty), file://
These are handled by the [[Icod.Wod.File.LocalFileHandler]] class and have the fewest restrictions.  Do not let the name mislead you.  The "Local" portion simply means there is a file system driver loaded which supports that path.  This is not merely Ntfs or ext4, but is also Cifs or Nfs or Cdfs or Fat or Fat32, etc.  If there is a driver for it, and one can access those file system objects per a normal path (ex, `/nfs/parc/foo/bar/baz.csv`, `\\someserver\foo\bar\baz.csv`) or with the `file://` scheme (ex, `file://C:\users\fred\foo.csv`) then then LocalFileHandler is used.  Local files may be identified either by absolutely pathname or by relative pathname (ex, `C:\foo\bar\baz.csv`, `..\foo\bar.csv`, `.\baz.csv`).