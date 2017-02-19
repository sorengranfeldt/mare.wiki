The overall configuration is written in XML and consists of these elements -

* _Rules_ element - Must be the first element in the file and can only exist once.
* _ExternalFiles_ element - is a subelement to the Rules element and must exist only once.
* _ManagementAgent_ element - is a subelement to the Rules element and can exist one or more times.
* [FlowRule](Flow-rule) element - is a subelement to the ManagementAgent element and can exist one or more times.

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

The [FlowRule](FlowRule) element is the essential elements of the configuration where you specify what you need to manipulate data between MV and CS objects. You can find some [samples rules](Sample rules) to maybe give you a better idea of the flexibility of the flow rules.