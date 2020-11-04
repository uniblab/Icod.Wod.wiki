The DataFileBase abstract class defines the minimum functionality for defining the columns of text data files.

== Inheritance ==
* Icod.Wod.Data.DataFileBase
** [[Icod.Wod.File.FileBase]]
*** [[Icod.Wod.File.FileDescriptor]]
**** [[Icod.Wod.File.IFile]]

== Properties ==
=== Columns ===
An array of zero or more [[Icod.Wod.Data.ColumnBase]] values specifying the columns of the data file.
=== Append ===
A System.Boolean specifying if the data written to the file should be appended to the file or if the file should be overwritten.

== See Also ==
* [[Icod.Wod.Data.FileExport]]
* [[Icod.Wod.Data.FileImport]]
* [[Icod.Wod.Data.ColumnBase]]
* [[Icod.Wod.Data.TextFileBase]]
* [[Icod.Wod.Data.JsonFile]]
* [[Icod.Wod.Data.XmlFile]]
* [[Icod.Wod.Data.ScalarFile]]