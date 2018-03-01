# FlowRuleCode
This type of flow rule allows you to write code in an external DLL, just as you weren't using the FIM.MARE framework. This option adds to the flexibility of the flow rules, so that anything that you cannot do with the built-in rules, you can write in your own DLL and use from there.

You can write a DLL and FIM.MARE will call the appropriate entry point in your DLL. It will call the [MapAttributesForImport](https://msdn.microsoft.com/en-us/library/microsoft.metadirectoryservices.imasynchronization.mapattributesforimport%28v=vs.100%29.aspx) for import rules and the [MapAttributesForExport](https://msdn.microsoft.com/en-us/library/microsoft.metadirectoryservices.imasynchronization.mapattributesforexport.aspx) for export rules.

Under the [Management Agent](Structure-of-the-configuration-file) element, you can specify the name of your own DLL that is to be called. You should specify the name of the DLL without path as it is expected that the custom DLL is present in the Extensions directory. Under ManagementAgent, insert a tag similar to this -

```xml
<CustomDLL>Custom.Encryption.Rules.Extension.dll</CustomDLL>
```
And if you have implemented, i.e. the MapAttributesForImport entrypoint in your custom DLL (void IMASynchronization.MapAttributesForImport(string FlowRuleName, CSEntry csentry, MVEntry mventry)), you can then create a FlowRule that looks similar to this -

```xml
<FlowRule Name="DecryptSsn" Direction="Import" xsi:type="FlowRuleCode">
	<SourceExpression>
		<Source Name="extensionAttribute3" xsi:type="Attribute" />
	</SourceExpression>
	<Target Name="ssn" ActionOnNullSource="Delete" />
</FlowRule>
```
The custom DLL is called with FlowRuleName set to the name (i.e. 'DecryptSsn') of the flowrule and the CSEntry and the MVEntry containing the values of the source attributes and the target attributes is also handed to the custom DLL. All processing and handling is expected to be done by the code in the custom DLL.

Below you can find the implementation in the custom DLL for the example here -

```C#
void IMASynchronization.MapAttributesForImport(string FlowRuleName, CSEntry csentry, MVEntry mventry)
{
    switch (FlowRuleName.ToLower())
    {
        case "decryptssn":
            string sourceAttr = "extensionAttribute3";
            string targetAttr = "cprNumber";
            if (csentry[sourceAttr].IsPresent)
            {
                mventry[targetAttr].Value = e.Decrypt(csentry[sourceAttr].StringValue, key);
            }
            else
            {
                mventry[targetAttr].Delete();
            }
            break;
    }
}
```

No transform or similar applies to this type of flow rule.