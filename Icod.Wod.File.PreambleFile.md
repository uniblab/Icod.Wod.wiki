The PreambleFile class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic to prepend the Preamble value to the head of the file.  This is identical behaviour to invoking the [[Icod.Wod.File.PrefixFile]] operation with a null or empty RecordSeparator value.

== Inheritance ==
* Icod.Wod.File.PreambleFile
** [[Icod.Wod.File.BinaryFileOperationBase]]
*** [[Icod.Wod.File.FileOperationBase]]
**** [[Icod.Wod.File.FileBase]]
***** [[Icod.Wod.File.FileDescriptor]]
****** [[Icod.Wod.File.IFile]]
**** [[Icod.Wod.IStep]]

== Properties ==
=== Preamble ===
The string to the head of the specified file(s).

== See Also ==
* [[Icod.Wod.File.PrefixFile]]
* [[Icod.Wod.File.BinaryFileOperationBase]]