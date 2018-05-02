This transform can be used inverse a bit on a source value (must be a boolean or a value that can be converted to a boolean). This is typically used to flip an active/inactive boolean value if you have systems that either use IsActive or IsInactive.

```xml
<Transform xsi:type="Not" />
```
The sample rule below flips/not's an active boolean from metaverse and flows it to the Deactivated boolean attribute in the connected system.
```xml
<FlowRule Name="Deactivated" Direction="Export" xsi:type="FlowRule">
  <SourceExpression>
    <Source Name="IsActive" xsi:type="Attribute">
      <Transforms>
        <Transform xsi:type="Not"/>
      </Transforms>
    </Source>
  </SourceExpression>
  <Target Name="Deactivated" ActionOnNullSource="Delete" />
</FlowRule>
```

_This transform is available from version 1.1.2158 and on_