The TouchZip class implements the [[Icod.Wod.File.ZipOperationBase]] class to obtain write access to the specified Zip archive.  The operation creates the specified Zip archive if it does not exist; otherwise it opens it for writing and then closes it after writing zero bytes, leaving the Zip archive file size unchanged but updating (if tracked by the target system) the last access and last write times.

## See Also
* [[Icod.Wod.File.RmZip]]
* [[Icod.Wod.File.FromZip]]
* [[Icod.Wod.File.ListZip]]
* [[Icod.Wod.File.TouchFile]]
* [[Icod.Wod.File.ExistsFile]]
* [[Icod.Wod.File.ZipOperationBase]]