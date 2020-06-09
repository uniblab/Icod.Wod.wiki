The FileBase abstract class extends the [[Icod.Wod.File.FileDescriptor]] class with several properties and an additional helper method primarily useful for processing text files.

## Properties
### CodePage
A string containing either the name of the code page (ex, `us-ascii`) or the number of the code page (ex, `437`).  The default value is `windows-1252`.

### WriteIfEmpty
A Boolean indicating if an output file should be generated if there is no output data.  If `true`, a file will always be generated even if it is empty; otherwise a file will be generated only if there is data to write.  The default value is `false`.

### BufferLength
The length of the buffer, in bytes, to use when reading-from or writing-to files.  The default value is `16384`.

### RecordSeparator
A String indicating how records are terminated in text-based data files.  The default value is a carriage-return+line-feed pair (`CRLF`, or `\r\n`, `&#13;&#10;`).  It should be noted some systems suffer from Unix brain damage and will improperly terminate their records with a base line-feed (`LF`, `\n`, `&#10;`).

## Methods
### GetEncoding
Returns the System.Text.Encoding to be used when working with the files described by this instance.

## See Also
* [[Icod.Wod.File.FileOperationBase]]
* [[Icod.Wod.File.FileDescriptor]]
* http://www.catb.org/jargon/html/U/Unix-brain-damage.html