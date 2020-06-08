The Work on Demand framework supports a great many file operations.  Not all operations are supported by all file systems or transports.

## [[Icod.Wod.File.FileOperationBase]] operations
### [[DeleteFile]]
Attempts to delete the specified file(s).
### [[ExecuteFile]]
Attempts to execute the specified file, blocking until completion.
### [[ExistsFile]]
Performs tasks conditional if one or more of the specified file(s) exist.
### [[MkDir]]
Attempts to create a directory.
### [[RmDir]]
Attempts to remove a directory.
### [[TouchFile]]
Creates the specified file if it does not exist; otherwise it opens it for writing and then closes it after writing zero bytes, leaving the file size unchanged but updating (if tracked by the target system) the last access and last write times.


## [[Icod.Wod.File.BinaryFileOperationBase]] operations
### [[AppendFile]]
Attempts to append a file to the end of another.
### [[CopyFile]]
Attempts to copy the specified file(s) from one location to another.
### [[DeflateFile]]
Uses the deflate algorithm to either compress or decompress the specified file(s).
### [[GzipFile]]
Uses the gzip algorithm to either compress or decompress the specified file(s).
### [[JsonToXml]]
Converts a Json file to an Xml file.
### [[PrefixFile]]
Prepends each line (or record) with specified text.
### [[PruneFile]]
Strips lines from the specified file(s) if completely empty.
### [[RebaseFile]]
Converts the specified file(s) from one code page to another.
### [[RenameFile]]
Attempts to change the name of a file.
### [[XmlToJson]]
Converts an Xml file to a Json file.
### [[XmlTransformFile]]
Transform the specified Xml file(s) by applying an Xsl (Xml Style sheet).


## [[Icod.Wod.File.FileOrDirectoryListerBase]] operations
### [[List]]
Lists the file and subdirectory entries of the specified directory in a specified output file.
### [[ListDirectory]]
Lists the directory entries of the specified directory in a specified output file.
### [[ListFile]]
Lists the file entries of the specified directory in a specified output file.


## [[Icod.Wod.File.CountBinaryFileOperationBase]] operation
### [[HeadFile]]
Writes the beginning portion of the specified file(s) to specified output file(s).
### [[TailFile]]
Writes the ending portion of the specified file(s) to specified output file(s).


## [[Icod.Wod.File.ZipOperationBase]]
### [[AddZip]]
Appends the specified file(s) to an existing Zip archive.
### [[MkZip]]
Creates a Zip archive and attaches any specified files.
### [[RmZip]]
Removes the specified file(s) from the Zip archive.
### [[TouchZip]]
Creates the specified Zip file if it does not exist; otherwise it opens it for writing and then closes it after writing zero bytes, leaving the file size unchanged but updating (if tracked by the target system) the last access and last write times.


## [[Icod.Wod.File.BinaryZipOperationBase]]
### [[ListZip]]
Lists the contents of a Zip archive to another file, much like a directory listing.
### [[FromZip]]
Extracts specified files from a Zip archive.