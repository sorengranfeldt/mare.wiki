# Configuring Management Agent 
On each Management that you wish to use to FIM.MARE.dll, you need to add the FIM.MARE.dll (or your copy) as the 'Rules extension name' of that MA.

This is done like this -

![](images/Configure-Extensions.png)

Once this is in place, you can move to the 'Configure Attribute Flow' and start creating advanced flow rules, i.e. like in the screen shots below -

![](images/Attribute-Flow1.png)

The name that you specify for your [flow rule](element-FlowRule) is the same name that you specify in the 'Advanced Import/Export Attribute Flow Options' under 'Flow rule name'. Remember that the name is case-sensitive, so use the same exact casing as in the XML.

![](images/Attribute-Flow2.png)

Also, remember to mark all relevant attributes (from CS and MV) as dependencies. This includes, not only the attributes that you use for your flows but also any attributes that you use for [conditions](Conditions) as these need to be available to the framework for evaluation.
