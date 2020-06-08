When a file operation is attempted, such as copying a file or removing a directory, the Path property of the corresponding [[Icod.Wod.File.FileDescriptor]] instance is analyzed to determine which particular handler should be invoked.  There are several types supported.

## Supported File Handlers
### ftp://,  ftps://
These are handled by the [[Icod.Wod.File.FtpFileHandler]] class.  

### http://, https://
These are handled by the [[Icod.Wod.File.HttpFileHandler]] class.  

### sftp://
These are handled by the [[Icod.Wod.File.SftpFileHandler]] class.  

### (empty), file://
These are handled by the [[Icod.Wod.File.LocalFileHandler]] class.  Do not let the name mislead you.  The "Local" portion simply means there is a file system driver loaded which supports that path.  This is not merely Ntfs or ext4, but is also Cifs or Nfs or Cdfs or Fat or Fat32, etc.  If there is a driver for it, and one can access those file system objects per a normal path (ex, `/nfs/parc/foo/bar/baz.csv`, `\\someserver\foo\bar\baz.csv`) or with the `file://` scheme (ex, `file://C:\users\fred\foo.csv`) then then LocalFileHandler is used.