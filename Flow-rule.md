A flow rule (hereafter called a rule) is a description of how, and maybe under what conditions, information should flow from a [source|Source] to a [target|Target] attribute - and even perhaps how the source value(s) should [transform|Transforms] in the process.

During transition from source to target, source values are converted to strings to be able to apply any [transforms|Transforms]. It is the responsibility of the [transform|Transforms] rules to make sure that the value handed to the target value corresponds to the datatype (or can be converted to the target datatype).

You can have several rules with the same name and use [conditions|Conditions] to determine which rule is applied to specific objects.

Each rule consists of the following elements -

* [Conditions](Conditions) _(optional)_
* [SourceExpression|SourceExpression] (contains one or more [sources|Source])
* [Target]

A typical rule looks like this

```xml
<FlowRule Name="AccountName" Direction="Export" xsi:type="FlowRule">
  <Conditions Operator="Or">
    <Condition></Condition>
    ...
  </Conditions>
  <SourceList>
    <Source Name="AccountName">
      <Transforms>
        <Transform xsi:type="Trim"/>
        <Transform xsi:type="ToUpper"/>
        ...
      </Transforms>
    </Source>
  </SourceList>
  <Target Name="sAMAccountName" ActionOnNullSource="None" />
</FlowRule>
```

Each rule must have these attributes -

* Name (required; used as the name of the flow rule specified in the Synchronization Manager)
* Direction (required; must be either 'Import' or 'Export')
* xsi:type (required; see below)

Each rule is linked to a [Management Agent|ManagementAgent] and you can have many rules under each MA.

Rule type is specified using the 'xsi:type' attribute and can be one of the following -
* [FlowRule]
* [FlowRuleCode]

Each rule has one or more [source|Source] attributes and a [target|Target] attribute. Values flow from the source attributes to the target attribute and can be [transformed|Transforms] after being read and before being written.

## Target element
A target describes a target attribute that should receive the [source value|Source]. A target value should be a CS or MV attribute (depending of flow direction of the rule)

A target value received from a [source|Source] can be [transformed|Transforms] before actually being applied to a target attribute value. For more information on transforming a value have a look at the possible [transforms|Transforms] that can be used.

### No source value
On target attributes, you can specify what action should be taken by supplying a value for the 'ActionOnNullSource' attribute, if no source value is present or the source value is blank. Possible actions are -

* None (this is the default and will throw an DeclineMapping exception)
* Delete
* SetDefault (use value from _DefaultValue_ attribute)
A typical target attribute is specified like this -

```xml
<Target Name="description" ActionOnNullSource="Delete" DefaultValue="Default description" />
```

You can have a look at some [samples rules|Sample rules] to maybe give you a better idea of the flexibility of the flow rules.