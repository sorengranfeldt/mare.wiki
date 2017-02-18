# Target element
A target describes a target attribute that should receive the [source value|Source]. A target value should be a CS or MV attribute (depending of flow direction of the rule)

## Transforms
A target value received from a [source|Source] can be [transformed|Transforms] before actually being applied to a target attribute value. For more information on transforming a value have a look at the possible [transforms|Transforms] that can be used.

## No source value
On target attributes, you can specify what action should be taken by supplying a value for the 'ActionOnNullSource' attribute, if no source value is present or the source value is blank. Possible actions are -

* None (this is the default and will throw an DeclineMapping exception)
* Delete
* SetDefault (use value from _DefaultValue_ attribute)
A typical target attribute is specified like this -

```xml
<Target
  Name="description" 
  ActionOnNullSource="Delete" 
  DefaultValue="Default description" 
/>
```

You can have a look at some [samples rules|Sample rules] to maybe give you a better idea of the flexibility of the flow rules.

