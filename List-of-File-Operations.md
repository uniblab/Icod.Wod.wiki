## [[Icod.Wod.File.FileOperationBase]] operations
### [[Icod.Wod.File.DeleteFile]]
Attempts to delete the specified file(s).
### [[Icod.Wod.File.ExecuteFile]]
Attempts to execute the specified file, blocking until completion.
### [[Icod.Wod.File.ExistsFile]]
Performs tasks conditional if one or more of the specified file(s) exist.
### [[Icod.Wod.File.MkDir]]
Attempts to create a directory.
### [[Icod.Wod.File.RmDir]]
Attempts to remove a directory.
### [[Icod.Wod.File.TouchFile]]
Creates the specified file if it does not exist; otherwise it opens it for writing and then closes it after writing zero bytes, leaving the file size unchanged but updating (if tracked by the target system) the last access and last write times.


### [[Icod.Wod.File.BinaryFileOperationBase]] operations
#### [[Icod.Wod.File.AppendFile]]
Attempts to append a file to the end of another.
#### [[Icod.Wod.File.CopyFile]]
Attempts to copy the specified file(s) from one location to another.
#### [[Icod.Wod.File.JsonToXml]]
Converts a Json file to an Xml file.
#### [[Icod.Wod.File.PrefixFile]]
Prepends each line (or record) with specified text.
#### [[Icod.Wod.File.PruneFile]]
Strips lines from the specified file(s) if completely empty.
#### [[Icod.Wod.File.RebaseFile]]
Converts the specified file(s) from one code page to another.
#### [[Icod.Wod.File.RenameFile]]
Attempts to change the name of a file.
#### [[Icod.Wod.File.SuffixFile]]
Appends each line (or record) with specified text.
#### [[Icod.Wod.File.XmlToJson]]
Converts an Xml file to a Json file.
#### [[Icod.Wod.File.XmlTransformFile]]
Transform the specified Xml file(s) by applying an Xsl (Xml Style sheet).


#### [[Icod.Wod.File.BinaryCompressedFileOperationBase]] operations
##### [[Icod.Wod.File.DeflateFile]]
Uses the deflate algorithm to either compress or decompress the specified file(s).
##### [[Icod.Wod.File.GzipFile]]
Uses the gzip algorithm to either compress or decompress the specified file(s).


#### [[Icod.Wod.File.CountBinaryFileOperationBase]] operations
##### [[Icod.Wod.File.HeadFile]]
Writes the beginning portion of the specified file(s) to specified output file(s).
##### [[Icod.Wod.File.TailFile]]
Writes the ending portion of the specified file(s) to specified output file(s).


#### [[Icod.Wod.File.FileOrDirectoryListerBase]] operations
##### [[Icod.Wod.File.List]]
Lists the file and subdirectory entries of the specified directory in a specified output file.
##### [[Icod.Wod.File.ListDirectory]]
Lists the directory entries of the specified directory in a specified output file.
##### [[Icod.Wod.File.ListFile]]
Lists the file entries of the specified directory in a specified output file.


### [[Icod.Wod.File.ZipOperationBase]] operations
#### [[Icod.Wod.File.AddZip]]
Appends the specified file(s) to an existing Zip archive.
#### [[Icod.Wod.File.MkZip]]
Creates a Zip archive and attaches any specified files.
#### [[Icod.Wod.File.RmZip]]
Removes the specified file(s) from the Zip archive.
#### [[Icod.Wod.File.TouchZip]]
Creates the specified Zip file if it does not exist; otherwise it opens it for writing and then closes it after writing zero bytes, leaving the file size unchanged but updating (if tracked by the target system) the last access and last write times.


#### [[Icod.Wod.File.BinaryZipOperationBase]] operations
##### [[Icod.Wod.File.ListZip]]
Lists the contents of a Zip archive to another file, much like a directory listing.
##### [[Icod.Wod.File.FromZip]]
Extracts specified files from a Zip archive.