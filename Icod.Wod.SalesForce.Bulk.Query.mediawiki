The Query class retrieves data from the SalesForce cloud via a SOQL.

== Inheritance ==
* Icod.Wod.SalesForce.Bulk.Query
** [[Icod.Wod.SalesForce.Bulk.AggregateOperationBase]]
*** [[Icod.Wod.Data.DbIODescriptorBase]]
**** [[Icod.Wod.Data.DbOperationBase]]
***** [[Icod.Wod.Data.DbDescriptorBase]]
**** [[Icod.Wod.Data.ITableSource]]
**** [[Icod.Wod.Data.ITableDestination]]
*** [[Icod.Wod.SalesForce.Bulk.IAggregateOperation]]

== Properties ==
=== ApiVersion ===
A System.Decimal, formatted to the tenths place, identifying which version-specific end-point of the SalesForce cloud to use.  The default value us <code>47.0</code>.
=== BatchSize ===
A System.Int32 specifying how many records the SalesForce cloud should process at a time, for delete, update, upsert, and insert operations; or how many at a time to return from a SOQL query.  The default value is <code>10000</code>.
=== Soql ===
The SOQL query to execute within the SalesForce cloud, specified as a System.String.

== See Also ==
* [[Icod.Wod.SalesForce.Bulk.AggregateOperationBase]]
* [[Icod.Wod.SalesForce.Bulk.Delete]]
* [[Icod.Wod.SalesForce.Bulk.Insert]]
* [[Icod.Wod.SalesForce.Bulk.Update]]
* [[Icod.Wod.SalesForce.Bulk.Upsert]]