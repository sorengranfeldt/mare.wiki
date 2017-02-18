# SubCondition
The subcondition type can be used to group conditions together as an 'Or' or an 'And' condition. By using this you can create very complex conditions that must be met. 

A condition of this type could look like this -

```xml
<Condition xsi:type="SubCondition" Operator="And">
  <Condition xsi:type="..." Source="MVEntry" AttributeName="..." Pattern="..." />
  <Condition xsi:type="..." Source="MVEntry" AttributeName="..." Pattern="..." />
</Condition>
```

The sub condition element must have the attribute 'Operator' which must have the value of either 'Or' or 'And'. If the operator has the value of 'Or', then just one or more of conditions within the sub condition must be true for the entire sub condition to be true. If the operator has the value of 'And', then all conditions within the sub condition must be true for the entire sub condition to be true.




