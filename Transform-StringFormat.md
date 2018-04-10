This transform builds a formatted string.

```xml
<Transform xsi:type="StringFormat" Format="00 00 00 00" ConvertToNumber="true" />
```

This transform has two parameters.

* _Format_ - Specifies output format (see more on [here](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings))
* _ConvertToNumber_ - If you need to format a number, you can specify true to convert to input value to a number before formatting is applied.

The example below formats a mobile number with spaces and fills in zeros (0) for missing digits -

```xml
<FlowRule Name="FormatMobile" Direction="Import" xsi:type="FlowRule">
  <SourceExpression>
    <Source Name="mobile" xsi:type="Attribute">
      <Transforms>
        <Transform xsi:type="StringFormat" Format="00 00 00 00" ConvertToNumber="true" />
      </Transforms>
    </Source>
  </SourceExpression>
  <Target Name="mobile" ActionOnNullSource="Delete" />
</FlowRule>
```
