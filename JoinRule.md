Feature planned for next version. Documentation pending

Creates a value that will be used to search for an MVEntry object to join with a CSEntry object. In this example, the objects in the metaverse have an accountname attribute without a preceeding domain name. So the values returned from the connector space is an accountname where the domain is removed using the [RegExReplace](transform).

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