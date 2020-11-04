The ColumnBase abstract class declares the features necessary to define a data column.

== Properties ==
=== Name ===
The name of the column.
=== Length ===
The length in characters of text in the column, or <code>-1</code> for undefined.  The default value is <code>-1</code>.
=== NullReplacementText ===
A System.String value to output when the underlying value is <code>null</code>.  The default value is <code>System.String.Empty</code>.

== See Also ==
* [[Icod.Wod.Data.TextFileColumn]]
* [[Icod.Wod.Data.LiteralColumn]]