Feature planned for next version. Documentation pending

```xml
<JoinRule Name="CleanAccountName">
  <SourceExpression>
    <Source Name="AccountName" xsi:type="Attribute">
      <Transforms>
        <Transform xsi:type="RegexReplace" Pattern="^.+\\" Replacement="" />
      </Transforms>
    </Source>
  </SourceExpression>
</JoinRule>
```