The JsonToXml class implements of the [[Icod.Wod.File.BinaryFileOperationBase]] abstract class, containing logic to translate the specified Json file(s) as Xml files to the Destination.

## Properties
### RootElementName
The name of the root element to append when transforming.
### ElementName
The name of a fictitious element to insert before transforming, such that the resultant Json is interpreted as `"{\"" + ElementName + "\":" + jsonDocument + "}"`.
### EncodeSpecialCharacters
A value to indicate whether to encode special characters when converting Json to Xml. If true, special characters like `:`, `@`, `?`, `#` and `$` in Json property names aren't used to specify Xml namespaces, attributes or processing directives.  Instead special characters are encoded and written as part of the Xml element name.
### WriteArrayAttribute
A value to indicate whether to write the Json.NET array attribute. This attribute helps preserve arrays when converting the written Xml back to Json.
### ChangeFileExtension
A Boolean which, if true, will append `.xml` to the name of the output document.  The default value is `true`.


## See Also
* [[Icod.Wod.File.XmlToJson]]
* [[Icod.Wod.File.XmlTransformFile]]
* [[Icod.Wod.File.BinaryFileOperationBase]]