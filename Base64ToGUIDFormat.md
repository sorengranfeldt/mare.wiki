This transform converts a base 64 encoded string into a regular GUID. There is an option to format the targeted GUID to a specific format using the FormatSpecifier paramenter. If no FormatSpecifier is specified, a binary GUID is returned. However, if a FormatSpecifier is provided, a string is returned using the format specified.

```xml
<Transform xsi:type="Base64ToGUID" />
```
