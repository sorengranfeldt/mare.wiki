This transform format dates from a specific format to FileTimeUTC.

```xml
<Transform xsi:type="FormatDate" FromFormat="yyyy-MM-dd HH:mm:ss"/>
```

This transform has one parameters.

* _FromFormat_ - The date format used to parse the source date.

The example below converts the value in employeeEndDate and exports it to the accountExpires in Active Directory (default value of 9223372036854775807 is 'Never Expires') -

```xml
<FlowRule Name="AccountExpires" Direction="Export" xsi:type="FlowRule">
  <SourceExpression>
    <Source Name="employeeEndDate" xsi:type="Attribute">
      <Transforms>
        <Transform xsi:type="ToFileTimeUTC" FromFormat="yyyy-MM-dd HH:mm:ss" />
      </Transforms>
    </Source>
  </SourceExpression>
  <Target Name="accountExpires" ActionOnNullSource="SetDefault" DefaultValue="9223372036854775807" />
</FlowRule>
```

> Available from version 1.2.2612 and later