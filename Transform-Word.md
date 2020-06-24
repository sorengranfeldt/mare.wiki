This transform extract a word from the value. The Word function returns a word contained within a string, based on parameters describing the delimiters to use and the word number to return.

```xml
<Transform xsi:type="Word" Number="1" Delimiters=" ,;" />
```

This transform has two parameters.

* _Number_ - The zero-based number identifying which word number should be returned.
* _Delimiters_ - A string representing the delimiters that should be used to identify words.

### Sample
Extract Firstname from displayName and export to description attribute. In this example, if not value found, the default value of 'None found' will be applied.

```xml
<FlowRule Name="FirstName" Direction="Export" xsi:type="FlowRule">
  <SourceExpression>
	<Source Name="displayName" xsi:type="Attribute">
	  <Transforms>
		<Transform xsi:type="Word" Number="0" Delimiters=" " />
	  </Transforms>
	</Source>
  </SourceExpression>
  <Target Name="description" ActionOnNullSource="SetDefault" DefaultValue="None found" />
</FlowRule>
```