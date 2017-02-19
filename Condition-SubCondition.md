The subcondition type can be used to group conditions together as an '_Or_' or an '_And_' condition. By using this, you can create very complex conditions that must be met. 

A condition of this type could look like this -

```xml
<Condition xsi:type="SubCondition" Operator="And">
  <Condition xsi:type="..." Source="MVEntry" AttributeName="..." Pattern="..." />
  <Condition xsi:type="..." Source="MVEntry" AttributeName="..." Pattern="..." />
</Condition>
```

The subcondition element must have the attribute 'Operator' which must have the value of either '_Or_' or '_And_'. If the operator has the value of '_Or_', then just one or more of conditions within the sub condition must be true for the entire sub condition to be true. If the operator has the value of '_And_', then all conditions within the sub condition must be true for the entire subcondition to be true.




