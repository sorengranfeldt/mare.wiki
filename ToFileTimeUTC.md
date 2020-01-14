This transform format dates from a specific format to FileTimeUTC.

```xml
<Transform xsi:type="FormatDate" FromFormat="yyyy-MM-dd HH:mm:ss"/>
```

This transform has one parameters.

* _FromFormat_ - The date format used to parse the source date.

The example below imports and converts whenCreated from Active Directory to the metaverse -

```xml
<FlowRule Name="AccountExpires" Direction="Export" xsi:type="FlowRule">
  <SourceExpression>
    <Source Name="adAccountExpires" xsi:type="Attribute">
      <Transforms>
        <Transform xsi:type="ToFileTimeUTC" FromFormat="yyyyMMddHHmmss.0Z" />
      </Transforms>
    </Source>
  </SourceExpression>
  <Target Name="accountExpires" ActionOnNullSource="Delete" />
</FlowRule>
```

> Available from version 1.2.2612 and later