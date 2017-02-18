# SourceExpression element
The SourceExpression element holds a list of one or more [sources|Source] elements. This element is required under each [flow rule|FlowRule].

If you configure more than one sources under source expression then values from the source (after transforms) are concatenated.

This means that you can use this to construct, i.e. a DisplayName from several attributes like FirstName and LastName, like below where a DisplayName is constructed to be GRANFELDT, Soeren and the LastName is uppercased by the [transform|Transforms] 'ToUpper'.

```xml
<SourceExpression>
  <Source Name="LastName" xsi:type="Attribute">
    <Transforms>
      <Transform xsi:type="ToUpper"/>
    </Transforms>
  </Source>
  <Source Value=" ," xsi:type="Constant"/>
  <Source Name="FirstName" xsi:type="Attribute"/>
</SourceExpression>
```