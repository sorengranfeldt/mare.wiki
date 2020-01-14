This transform converts a base 64 encoded string into a regular GUID. There is an option to format the targeted GUID to a specific format using the FormatSpecifier paramenter. If no FormatSpecifier is specified, a binary GUID is returned. However, if a FormatSpecifier is provided, a string is returned using the format specified.

```xml
<Transform xsi:type="Base64ToGUIDFormat" FormatSpecifier="D" />
```

This transform takes one optional parameter -
* FormatSpecifier - _(optional)_ This is a format specifier to format GUID to a specific format. For a reference of format specifiers, see [format specifiers](https://docs.microsoft.com/en-us/dotnet/api/system.guid.tostring?view=netframework-4.8)

> Available from version 1.2.2612