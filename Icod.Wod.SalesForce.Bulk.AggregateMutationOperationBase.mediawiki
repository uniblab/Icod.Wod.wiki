The AggregateMutationOperationBase abstract class defines operations which mutate SalesForce cloud records, such as delete, insert, updated, and upsert.

== Inheritance ==
* Icod.Wod.SalesForce.Bulk.AggregateMutationOperationBase
** [[Icod.Wod.SalesForce.Bulk.AggregateOperationBase]]
*** [[Icod.Wod.Data.DbIODescriptorBase]]
**** [[Icod.Wod.Data.DbOperationBase]]
***** [[Icod.Wod.Data.DbDescriptorBase]]
**** [[Icod.Wod.Data.ITableSource]]
**** [[Icod.Wod.Data.ITableDestination]]
*** [[Icod.Wod.SalesForce.Bulk.IAggregateOperation]]

== Properties ==
=== Error ===
An optional [[Icod.Wod.SalesForce.DbDestination]] to where Error results should be written.
=== MissingSchemaAction ===
A System.Data.MissingSchemaAction value which specifies how the internal System.Data.DataAdapter should behave.  The default value is <code>Passthrough</code>.
=== MissingMappingAction ===
A System.Data.MissingMappingAction value which specifies how the internal System.Data.DataAdapter should behave.  The default value is <code>Add</code>.
=== Object ===
A System.String which identifies the object (table) in the SalesForce cloud to which the operation applies.
=== Success ===
An optional [[Icod.Wod.SalesForce.DbDestination]] to where Success results should be written.

== See Also ==
* [[Icod.Wod.SalesForce.Bulk.AggregateOperationBase]]
* [[Icod.Wod.SalesForce.Bulk.Delete]]
* [[Icod.Wod.SalesForce.Bulk.Insert]]
* [[Icod.Wod.SalesForce.Bulk.Update]]
* [[Icod.Wod.SalesForce.Bulk.Upsert]]
* [https://developer.salesforce.com/docs/atlas.en-us.api_bulk_v2.meta/api_bulk_v2/bulk_ingest.htm]