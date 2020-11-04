The TextFileBase abstract class defines the features common between [[Icod.Wod.Data.DelimitedFile]] and [[Icod.Wod.Data.FixedWidthFile]].

== Inheritance ==
* Icod.Wod.Data.TextFileBase
** [[Icod.Wod.Data.DataFileBase]]
*** [[Icod.Wod.File.FileBase]]
**** [[Icod.Wod.File.FileDescriptor]]
***** [[Icod.Wod.File.IFile]]
*** [[Icod.Wod.Data.ITableDestination]]
*** [[Icod.Wod.Data.ITableSource]]
** [[Icod.Wod.Data.IRecordSeparator]]

== Properties ==
=== HasHeader ===
A System.Boolean value indicating if the file has column headers as the first record.  The default value is <code>true</code>.
=== Skip ===
A System.Int32 indicating the number of records to pass over before processing the file.  The default value is <code>0</code>.
=== ConvertEmptyStringToNull ===
A System.Boolean indicating that, if <code>true</code>, columns matching <code>System.String.Empty</code> should be converted to <code>null</code> before further processing.  The default value is <code>true</code>.
=== TrimValues ===
A System.Boolean specifying to trim all values of white space if <code>true</code>.  The default value is <code>true</code>.
=== NullReplacementText ===
A System.String to replace <code>null</code> values.

== See Also ==
* [[Icod.Wod.Data.DelimitedFile]]
* [[Icod.Wod.Data.FixedWidthFile]]
* [[Icod.Wod.Data.DataFileBase]]
* [[Icod.Wod.Data.IRecordSeparator]]
