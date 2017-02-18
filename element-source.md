# <Source> element
A source describes a source value to use for flowing information to a target attribute. A source value can be one of the following -

* Values from one or more CS or MV attributes (depending of flow direction)
* A constant value
A source value can be [transformed|Transforms] before being handed to the [target attribute|Target] for further processing. For more information on transforming a value have a look at the possible [transforms|Transforms] that can be used.

On each source element, you must specify type using the attribute 'xsi:type' attribute. Possible values are -

* Attribute
** For CSEntry/imports  rules: The name of the source attribute can be either the name of the actual attribute or one of the following special value, {"[DN]"}, {"[RDN]"}, {"[ObjectType]"} or {"[ConnectionChangeTime]"}
** For MVEntry/exports  rules: The name of the source attribute can be either the name of the actual attribute or one of the following special value, {"[DN]"}, {"[ObjectType]"}
* Constant

A typical attribute source value is specified like this -

```xml
<Source Name="displayName" xsi:type="Attribute">
  <Transforms>
    <Transform xsi:type="ToUpper"/>
  </Transforms>
</Source>
```

and a typical constant source value looks like this -

```xml
<Source xsi:type="Constant" Value=" <text or number> "/>
```

Please note that transforms cannot be applied to constants, only to attribute values.

You can have a look at some [samples rules|Sample rules] to maybe give you a better idea of the flexibility of the flow rules.


