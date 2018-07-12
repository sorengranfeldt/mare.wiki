By applying conditions to a flow rule, you can limit the scope of the flow rule to only be applied to certain objects. This way you can have more flow rules with the same name and have different flows for the same objects on the same Management Agent. An example of this could be to flow a special text to the 'description' attribute of only disabled users and another text to that same attribute for enabled users.

Conditions for a [flow rules](flow-rule) can have subconditions with a different operator, allowing you to build very complex conditions for a rule. A sample condition for a rule could look like this -

```xml
<FlowRule Name="AccountName" Direction="Export" xsi:type="FlowRule">
  <Conditions Operator="Or">
    <Condition xsi:type="ObjectClassMatch" Source="CSEntry" Target="MVEntry" Pattern="^person" />
    <Condition xsi:type="SubCondition" Operator="And">
      <Condition xsi:type="SourceValueMatch" Source="MVEntry" AttributeName="company" Pattern="^Sales|Purchase$" />
      <Condition xsi:type="SourceValueMatch" Source="MVEntry" AttributeName="city" Pattern="^Beijing|New York$" />
    </Condition>
  </Conditions>
  <SourceExpression>
    ...
  </SourceExpression>
  <Target Name="..." ActionOnNullSource="..." />
</FlowRule>
```

**IMPORTANT** - Please note that you can only use attribute values for conditions from attributes that you have specified as dependencies on the MA using the FIM Synchronization Service Manager.

The Condition element and the subcondition element must have an 'Operator' type which can be either '_Or_' or '_And_' - and that operator applies to all conditions within that condition. This way you can have an overall '_Or_' condition consisting of one or more sub conditions. So the condition element should look similar to below -

```xml
<Conditions Operator="Or">
  ...
  <Condition xsi:type="SubCondition" Operator="And">
    ...
  </Condition>
</Conditions>
```

You can have the following condition types specified by the 'xsi:type' attribute -

* [Subcondition](Condition-Subcondition)
* [ObjectClassMatch](Condition-ObjectClassMatch)
* [SourceValueMatch](Condition-SourceValueMatch)
* [SourceValueNotMatch](Condition-SourceValueNotMatch)
* [IsPresent](Condition-IsPresent)
* [IsNotPresent](Condition-IsNotPresent)
* [ConnectedTo](Condition-ConnectedTo)
* [NotConnectedTo](Condition-NotConnectedTo)

If no [flow rules](flow-rule) with valid conditions can be found, a [DeclineMappingException](https://msdn.microsoft.com/en-us/library/windows/desktop/ms695475%28v=vs.85%29.aspx) is thrown. This exception is thrown to allow attributes from a management agent with a lower precedence to flow to the metaverse - or for another flow rule to be applied.
