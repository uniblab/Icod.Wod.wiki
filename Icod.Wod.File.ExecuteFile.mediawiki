The ExecuteFile class implements of the [[Icod.Wod.File.FileOperationBase]] abstract class.  This attempts to execute the specified file and will block until the process terminates.

== Inheritance ==
* Icod.Wod.File.ExecuteFile
** [[Icod.Wod.File.FileOperationBase]]
*** [[Icod.Wod.File.FileBase]]
**** [[Icod.Wod.File.FileDescriptor]]
***** [[Icod.Wod.File.IFile]]
*** [[Icod.Wod.File.IStep]]

== Properties ==
=== Args ===
Arguments to be passed to the specified executable.
=== WorkingDirectory ===
The directory from which the resultant process should execute.  The child process will use the current working directory if this property is <code>null</code> or empty.  The default value is <code>null</code>.
=== SuccessExitCode ===
An System.Int32 value which the process will report upon termination if it successfully completed.  The default value is <code>0</code>.
=== RequireSuccessExitCode ===
A Boolean which, if <code>true</code>, will cause the task to throw an Exception if the exit code does not match the aforementioned SuccessExitCode.  If <code>false</code> then no such Exception is thrown.  The default value is </code>.

== See Also ==
* [[Icod.Wod.File.FileOperationBase]]
* [[List of File Operations]]