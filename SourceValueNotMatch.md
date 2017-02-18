# SourceValueNotMatch
This condition type can be used to limit the scope of a flow rule to objects where an attribute value does not match a certain value. The matching using regular expressions to check to an attribute value.

A condition of this type could look like this -

```xml
<Condition xsi:type="SourceValueNotMatch" Source="MVEntry" AttributeName="city" Pattern="^New York|Beijing$" />
```

The attribute 'Name' holds the name of the attribute to check. And the attribute 'Source' can have the value of either 'CSEntry' or 'MVEntry' and determines whether the check is done against the Connector Space object (CSEntry) or the Metaverse object (MVEntry).

The attribute 'Pattern' holds the regular expression pattern that cannot match for the condition to return true.
