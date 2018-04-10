This transform format dates from a specific format to another format. It will also support converting values of filetime to regular dates, i.e. converting lastLogonTimeStamp to a normal date format.

```xml
<Transform xsi:type="FormatDate" DateType="FileTimeUTC" ToFormat="yyyy-MM-dd hh:MM:ss"/>
<Transform xsi:type="FormatDate" DateType="DateTime" FromFormat="yyyy-MM-dd" ToFormat="yyyy-MM-dd hh:MM:ss"/>
```

This transform has three parameters.

* _DateType_ - Specifies what format the source date has. This value can be either 'FileTimeUTC' or 'DateTime'. If you specify DateTime, the FromFormat is used to parse the date value.
* _FromFormat_ - The date format used to parse the source date. This is only needed when source is a date, not when source is a file time.
* _ToFormat_ - The date format to output.

The example below imports and converts whenCreated from Active Directory to the metaverse -

```xml
<FlowRule Name="WhenCreated" Direction="Import" xsi:type="FlowRule">
  <SourceExpression>
    <Source Name="whenCreated" xsi:type="Attribute">
      <Transforms>
        <Transform xsi:type="FormatDate" FromFormat="yyyyMMddHHmmss.0Z" DateType="DateTime" ToFormat="yyyy-MM-dd hh:MM:ss"/>
      </Transforms>
    </Source>
  </SourceExpression>
  <Target Name="adWhenCreated" ActionOnNullSource="Delete" />
</FlowRule>
```

