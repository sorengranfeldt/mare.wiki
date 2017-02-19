# Installing FIM.MARE
To install the FIM.MARE framework, all you have to do is copy the FIM.MARE.dll and the FIM.MARE.config.xml to the Extensions directory on your FIM/MIM Synchronization Service server.

![](images/extensions-dir.png)

The extensions directory is typically located in C:\Program Files\Microsoft Forefront Identity Manager\2010\Synchronization Service\Extensions

You can have multiple or different versions of the framework running at the same time. For information on how to do this, please see [Configuration](configuring-management-agent).

# Configuring
On each Management that you wish to use to FIM.MARE.dll, you need to add the FIM.MARE.dll (or your copy) as the 'Rules extension name' of that MA.

This is done like this -

![](images/Configure-Extensions.png)

Once this is in place, you can move to the 'Configure Attribute Flow' and start creating advanced flow rules, i.e. like in the screen shots below -

![](images/Attribute-Flow1.png)

The name that you specify for your [flow rule](element-FlowRule) is the same name that you specify in the 'Advanced Import/Export Attribute Flow Options' under 'Flow rule name'. Remember that the name is case-sensitive, so use the same exact casing as in the XML.

![](images/Attribute-Flow2.png)

Also, remember to mark all relevant attributes (from CS and MV) as dependencies. This includes, not only the attributes that you use for your flows but also any attributes that you use for [conditions](Conditions) as these need to be available to the framework for evaluation.

## Different configuration files
The configuration for FIM.MARE is stored in the FIM.MARE.config.xml file which much be [placed in|installing] the Extensions directory along with the FIM.MARE.dll. You can have separate configuration files per MA if you so wish. By copying FIM.MARE.dll to another DLL filename in the [extensions directory](installing), you will make FIM.MARE load a configuration file with the same name as the DLL followed by '.config.xml', i.e. copy FIM.MARE.dll to FIM.MARE.ma-name.dll and create a configuration file with the filename 'FIM.MARE.ma-name.config.xml'. This way you can also have different versions of FIM.MARE running.

!! Structure of configuration file
The overall configuration is written in XML and consist of of these elements -

* [<Rules>|Rules] element - Must be the first element in the file and can only exist once.
* [<ExternalFiles>|ExternalFiles] element - is a sub element to the <Rules> element and exist one.
* [<ManagementAgent>|ManagementAgent] element - is a sub element to the <Rules> element and must exist one or more times.
* [<FlowRule>|FlowRule] element - is a sub element to the <ManagementAgent> element and can exist one or more times.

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

The [<FlowRule>|FlowRule] element is the essential elements of the configuration where you specify what you have you need to manipulate data between MV and CS objects. You can find some [samples rules|Sample rules] to maybe give you a better idea of the flexibility of the flow rules.

