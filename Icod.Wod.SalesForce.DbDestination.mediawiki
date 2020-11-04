The DbDestination class connects SalesForce operations to a database.

== Inheritance ==
* Icod.Wod.SalesForce.DbDestination
** [[Icod.Wod.Data.DbIODescriptorBase]]
*** [[Icod.Wod.Data.DbOperationBase]]
**** [[Icod.Wod.Data.DbDescriptorBase]]
*** [[Icod.Wod.Data.ITableSource]]
*** [[Icod.Wod.Data.ITableDestination]]

== Properties ==
=== MissingSchemaAction ===
A System.Data.MissingSchemaAction value specifying the action to take when adding data to the System.Data.DataSet and the required System.Data.DataTable or System.Data.DataColumn is missing.  The default value is <code>Ignore</code>.
=== MissingMappingAction ===
A System.Data.MissingMappingAction specifying the action that occurs when a mapping is missing from a source table or column.  The default value is <code>Ignore</code>.

== See Also ==
* [[Icod.Wod.Data.DbIODescriptorBase]]
* [[Icod.Wod.SalesForce.Bulk.AggregateMutationOperationBase]]
* [[Icod.Wod.SalesForce.Rest.RestSelect]]