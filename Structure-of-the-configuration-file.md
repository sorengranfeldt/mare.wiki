The overall configuration is written in XML and consists of these elements -

* _Rules_ element - Must be the first element in the file and can only exist once.
* _ManagementAgent_ element - is a subelement to the Rules element and can exist one or more times.
* [FlowRule](Flow-rule) element - is a subelement to the ManagementAgent element and can exist one or more times.
* [ExternalFiles](ExternalFiles) element - is a subelement to the Rules element and must exist only once.

The overall configuration XML document must follow this structure -

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Rules xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ExternalFiles>
    ...
  </ExternalFiles>
  <ManagementAgent Name="name-of-ma1">
    <FlowRule Name="name-of-rule" Direction="Export" xsi:type="FlowRule">
      ...
    </FlowRule>
  </ManagementAgent>
  <ManagementAgent Name="name-of-ma2">
    <CustomDLL>ma2.custom.rulesextension.dll</CustomDLL>
    <FlowRule Name="name-of-rule" Direction="Export" xsi:type="FlowRuleCode">
      ...
    </FlowRule>
  </ManagementAgent>
</Rules>
```

## Rules element
The rules element must be the root element of the configuration file and can only contain subelements of one of following types -

* _ManagementAgent_
* [FlowRule](flow-rule)
* [JoinRule](JoinRule)
* [ExternalFiles](ExternalFiles)


## ManagementAgent element
This element is a parent element for all flow rules that belongs to a specific Management Agent. There is nothing specific to configure for this element besides the name, which must match the name of the MA in the FIM Synchronization Service Manager that you want to use the flow rules with.

```xml
<ManagementAgent Name="inceptio.local">
  <CustomDLL>my.rules.dll</CustomDLL>
</ManagementAgent>
```

Under this element, you can also specify the element <CustomDLL> which can hold the name of an external DLL that can be called if you specify a flow rule of type [FlowRuleCode] under this MA. The DLL that is specified here must exist in the Extensions directory - and it will be loaded whenever the FIM.MARE.dll is loaded by the FIM Synchronization Service

The [FlowRule](FlowRule) element is the essential elements of the configuration where you specify what you need to manipulate data between MV and CS objects. You can find some [samples rules](Sample rules) to maybe give you a better idea of the flexibility of the flow rules.