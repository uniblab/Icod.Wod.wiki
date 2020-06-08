The PruneFile class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic which copies all lines (or records) of the specified text file(s) to Destination, omitting any empty lines (or records).

## Properties
### TrimLines
A Boolean indicating if lines should be trimmed (have leading and trailing white-space removed) before comparing to the empty string.  If `true`, then all lines are trimmed of leading and trailing before comparison.  If `true`, all lines are trimmed of leading and trailing white-space before being written to Destination.

## See Also
* [[Icod.Wod.File.BinaryFileOperationBase]]