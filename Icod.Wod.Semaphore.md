The Semaphore class is a helper class which contains either a global kernel-mode Semaphore, if a name is supplied to the constructor, or a local user-mode if no name is supplied to the constructor.  In either case, the interface and mechanics are identical and only private implementation behaviour differs.  Because the interface is common, logic can be made fairly generic and in an implementation which is entirely agnostic regarding if the Semaphore is either kernel- or user-mode.  If the maximum count equals -1, then a null-mode Semaphore is used.  A null-mode semaphore is a user-mode semaphore that performs no blocking at all.

== Inheritance ==
* Icod.Wod.Semaphore
** System.IDisposable

== Methods ==
=== Dispose ===
Ensures the privately allocated semaphore resources are properly disposed.
=== Release ===
Releases the underlying Semaphore object just one time.
=== Wait ===
Blocks the invoking thread indefinitely, or for a specific value measured in milliseconds, or for a specific System.TimeSpan value, depending on which override is invoked.

== See Also ==
* [[Icod.Wod.SalesForce.Bulk.JobProcess]]
* [https://docs.microsoft.com/en-us/dotnet/api/system.threading.semaphore?view=netcore-3.1]
* [https://docs.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim?view=netcore-3.1]