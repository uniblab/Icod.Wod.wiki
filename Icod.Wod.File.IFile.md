The IFile interface defines the fundamental properties which describe a file.  This is the root of all file-based operations and all file-based structures.

## Properties
### Name
The name component of the file's pathname.  This can be simple (ex, `foo.csv`), may contain wildcards (ex, `foo.*`), or, in the case of many http-based services, contain the resource name and/or query string (ex, `eployeeList?type=Employees`).  This is combined with the following Path property to generate a pathname.  If null or empty, then the Path is assumed to be the full pathname.

### Path
The path or pathname portion of the file.  If the aforementioned Name property is null or empty, then this is interpreted to be a full pathname (ex, `https://www.example.com/employees/list?type=FullTime`, `C:\users\fred\foo.csv`).
Supported paths include any filesystem for which the host environment has a driver (FAT, FAT32, CDFS, CIFS, NTFS, NFS, all the various file systems in the UNIX and Linux world, et al.), or any valid Ftp/Ftps/Sftp/Http/Https Url or "directory" fragment (ex, `https://www.example.com/services/EmployeeList`).
Local paths may be absolute (ex, `C:\users\fred`, `/usr/fred`) or relative (ex, `..\..\jobs\daily`, `.\foo\bar\baz`).  Paths are relative to the current working directory.

### RegexPattern
If present, this regular expression is used to further refine search matches.  For example, there may be many files matched by the Name of `foo*.csv`, but we might only care about those named `foo` followed by three digits.  Thus we might use `foo*.csv` for the Name property and the RegexPattern would be `foo(\d{3})\.csv$`.

### SearchOption
An enumeration corresponding to the System.IO.SearchOption values, with identical semantics.  This is governs how files are located.  Often used in conjunction with the aforementioned RegexPattern property.

### Username
The Username credential when accessing ftp/ftps/sftp/http/https resources.  This may be null or empty.

### Password
The Password credential when accessing ftp/ftps/sftp/http/https resources.  This may be null or empty.

### UsePassive
A Boolean indicating if, when accessing resources via Ftp or Ftps, if the PASV mode should be engaged.

### SshKeyFile
An [[Icod.Wod.File.SshKeyFileDescriptor]] implementation specifying the Ssh key to use.

## See Also
* [[Icod.Wod.File.FileDescriptor]]
* [[Icod.Wod.File.SshKeyFileDescriptor]]
* [https://www.ietf.org/rfc/rfc959.txt]