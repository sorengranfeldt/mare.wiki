# ManagementAgent element
This element is a parent element for all flow rules that belongs to a specific Management Agent. There is nothing specific to configure for this element besides the name, which must match the name of the MA in the FIM Synchronization Service Manager that you want to use the flow rules with.

```xml
<ManagementAgent Name="inceptio.local">
  <CustomDLL>my.rules.dll</CustomDLL>
</ManagementAgent>
```

Under this element, you can also specify the element <CustomDLL> which can hold the name of an external DLL that can be called if you specify a flow rule of type [FlowRuleCode] under this MA. The DLL that is specified here must exist in the Extensions directory - and it will be loaded whenever the FIM.MARE.dll is loaded by the FIM Synchronization Service.
