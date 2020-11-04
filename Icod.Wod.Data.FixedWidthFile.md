The FixedWidthFile class implements the [[Icod.Wod.Data.TextFileBase]] abstract class to read-from and write-to fixed-width text files.

== Inheritance ==
* Icod.Wod.Data.FixedWidthFile 
** [[Icod.Wod.Data.TextFileBase]]
*** [[Icod.Wod.Data.DataFileBase]]
**** [[Icod.Wod.File.FileBase]]
***** [[Icod.Wod.File.FileDescriptor]]
****** [[Icod.Wod.File.IFile]]
**** [[Icod.Wod.Data.ITableDestination]]
**** [[Icod.Wod.Data.ITableSource]]
*** [[Icod.Wod.Data.IRecordSeparator]]

== Properties ==
=== ConvertEmptyStringToNull ===
A System.Boolean determining if the values comparing to System.String.Empty will be converted to <code>null</code> before further processing.  The default value is <code>true</code>.
=== TrimValues ===
A System.Boolean determining if the values will be trimmed of white space.  The default value is <code>true</code>.

== See Also ==
* [[Icod.Wod.Data.TextFileBase]]
* [[Icod.Wod.Data.DelimitedFile]]
