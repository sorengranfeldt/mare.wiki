This condition type can be used to check whether an MVEntry has a connector to a specific Management Agent (MA). This condition will return 'True' if no connector to the specified MA is present.

A condition of this type could look like this -

```xml
<Condition xsi:type="NotConnectedTo" Source="MVEntry" MA="HR" />
```

The attribute 'Source' can only have the value of 'MVEntry'. The attribute 'MA' holds the name of the MA to check against.

> Available from version 1.2 and later