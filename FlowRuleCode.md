# FlowRuleCode
This type of flow rule allows you to write code in an external DLL, just as you weren't using the FIM.MARE framework. This option adds to the flexibility of the flow rules, so that anything that you cannot do with the built-in rules, you can write in your own DLL and use from there.

You can write a DLL and FIM.MARE will call the appropriate entry point in your DLL. It will call the [MapAttributesForImport](https://msdn.microsoft.com/en-us/library/microsoft.metadirectoryservices.imasynchronization.mapattributesforimport%28v=vs.100%29.aspx) for import rules and the [MapAttributesForExport](https://msdn.microsoft.com/en-us/library/microsoft.metadirectoryservices.imasynchronization.mapattributesforexport.aspx) for export rules.

Under the [Management Agent](Structure-of-the-configuration-file) element, you can specify the name of your own DLL that is to be called. You should specify the name of the DLL without path as it is expected that the custom DLL is present in the Extensions directory.

Then you can create a FlowRule that looks similar to this -

``xml
		<FlowRule Name="DecryptSsn" Direction="Import" xsi:type="FlowRuleCode">
			<SourceExpression>
				<Source Name="extensionAttribute" xsi:type="Attribute" />
			</SourceExpression>
			<Target Name="cprNumber" ActionOnNullSource="Delete" />
		</FlowRule>
``

No transform or similar applies to this type of flow rule.