Export data from a database to a file identified by Destination.

== Inheritance ==
* Icod.Wod.Data.FileExport
** [[Icod.Wod.Data.DbIODescriptorBase]]
*** [[Icod.Wod.Data.DbOperationBase]]
**** [[Icod.Wod.Data.DbDescriptorBase]]
*** [[Icod.Wod.Data.ITableSource]]
*** [[Icod.Wod.Data.ITableDestination]]

== Properties ==
=== MissingSchemaAction ===
A System.Data.MissingSchemaAction value specifying the action to take when adding data to the System.Data.DataSet and the required System.Data.DataTable or System.Data.DataColumn is missing.  The default value is <code>Add</code>.
=== MissingMappingAction ===
A System.Data.MissingMappingAction specifying the action that occurs when a mapping is missing from a source table or column.  The default value is <code>Passthrough</code>.
=== Destination ===
An [[Icod.Wod.Data.DataFileBase]] specifying the file to which the data is to be written from the database.

== See Also ==
* [[Icod.Wod.Data.FileImport]]
* [[Icod.Wod.Data.DataFileBase]]
* [Icod.Wod.Data.DbIODescriptorBase]]