To install the FIM.MARE framework, all you have to do is copy the FIM.MARE.dll and the FIM.MARE.config.xml to the Extensions directory on your FIM/MIM Synchronization Service server.

![](images/extensions-dir.png)

The extensions directory is typically located in C:\Program Files\Microsoft Forefront Identity Manager\2010\Synchronization Service\Extensions

> *IMPORTANT*_ - This kit requires an eventlog source named 'FIM.MARE' in the Application log on the FIM Synchronization Server. You should create the event log source prior to using the FIM.MARE.dll.

This PowerShell command creates the required event log and event source on FIM Synchronization Service computer (requires PowerShell 3.0 or higher and must run with administrative privileges) -

```Powershell
New-EventLog -Source "FIM.MARE" -LogName Application
```

# Configuring the Management Agent
On each Management Agent that you wish to use to FIM.MARE.dll, you need to add the FIM.MARE.dll (or your copy) as the 'Rules extension name' of that MA.

This is done like this -

![](images/Configure-Extensions.png)

Once this is in place, you can move to the 'Configure Attribute Flow' and start creating advanced flow rules, i.e. like in the screen shots below -

![](images/Attribute-Flow1.png)

The name that you specify for your [flow rule](element-FlowRule) is the same name that you specify in the 'Advanced Import/Export Attribute Flow Options' under 'Flow rule name'. Remember that the name is case-sensitive, so use the same exact casing as in the XML.

![](images/Attribute-Flow2.png)

Also, remember to mark all relevant attributes (from CS and MV) as dependencies. This includes, not only the attributes that you use for your flows but also any attributes that you use for [conditions](Conditions) as these need to be available to the framework for evaluation.

You can have multiple or different versions of the framework running at the same time.


## Different configuration files
The configuration for FIM.MARE is stored in the FIM.MARE.config.xml file which must be placed in the Extensions directory along with the FIM.MARE.dll. You can have separate configuration files per MA if you so wish. By copying FIM.MARE.dll to another DLL filename in the extensions directory, you will make FIM.MARE load a configuration file with the same name as the DLL followed by '.config.xml', i.e. copy FIM.MARE.dll to '_FIM.MARE.ma-name.dll'_ and create a configuration file with the filename '_FIM.MARE.ma-name.config.xml_'. This way you can also have different versions of FIM.MARE running.


