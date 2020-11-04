The ColumnMap class exists to facilitate the mapping of columns between two different data sources whose names may not match up.

== Properties ==
=== Skip ===
A System.Boolean which indicates that if <code>true</code>, then the column should not be included at all in processing.  The default value is <code>false</code>.
=== FromName ===
The column name of the source.
=== ToName ===
The column name of the destination.

== See Also ==
* [[Icod.Wod.Data.DbOperationBase]]