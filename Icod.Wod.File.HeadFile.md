The HeadFile class implements the [[Icod.Wod.File.CountBinaryFileOperationBase]] class to copy to the Destination only the beginning of the specified file(s).

## Properties
### Count
The number of lines of interest.  If this value is positive, then only the first Count lines are copied.  If this value is negative, then Count is interpreted to mean all except the last lines of the specified file(s).  Ex: `25` would mean the first 25 lines, where as `-10` would mean all but the last 10 lines of the file.


## See Also
* [[Icod.Wod.File.TailFile]]
* [[Icod.Wod.File.CountBinaryFileOperationBase]]