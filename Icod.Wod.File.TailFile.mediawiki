The TailFile class implements the [[Icod.Wod.File.CountBinaryFileOperationBase]] class to copy to the Destination only the end of the specified file(s).  If the Count property is <code>0</code>, then the source file(s) are simply copied as-is.  If the Count property is positive, then only the last Count lines are copied.  If the Count property is negative, then Count is interpreted to mean all except the first lines of the specified file(s).  Ex: <code>25</code> would mean the last 25 lines, where as <code>-10</code> would mean all but the first 10 lines of the file.

== Inheritance ==
* Icod.Wod.File.TailFile
** [[Icod.Wod.File.CountBinaryFileOperationBase]]
*** [[Icod.Wod.File.BinaryFileOperationBase]]
**** [[Icod.Wod.File.FileOperationBase]]
***** [[Icod.Wod.File.FileBase]]
****** [[Icod.Wod.File.FileDescriptor]]
******* [[Icod.Wod.File.IFile]]
***** [[Icod.Wod.IStep]]

== Properties ==
=== Count ===
The number of lines of interest.  If this value is positive, then only the last Count lines are copied.  If this value is negative, then Count is interpreted to mean all except the first lines of the specified file(s).  Ex: `25` would mean the last 25 lines, where as `-10` would mean all but the first 10 lines of the file.

== See Also ==
* [[Icod.Wod.File.HeadFile]]
* [[Icod.Wod.File.CountBinaryFileOperationBase]]