# LookupMVValue
This transform will do a metaverse lookup and return a value from an attribute or DN from the first metaverse object found. This can be used to, i.e. lookup a managers email or DN

```xml
<Transform xsi:type="LookupMVValue" LookupAttributeName="accountName" ExtractValueFromAttribute="mail" />
```

or 

```xml
<Transform xsi:type="LookupMVValue" LookupAttributeName="accountName" ExtractValueFromAttribute="[DN]" MAName="inceptio.local"/>
```

This transform has two or three parameters.

* _LookupAttributeName_ - this is the attribute name to search
* _ExtractValueFromAttribute_ - this is the attribute name to extract a value from. If you specify '[DN]', the DN of the CS object of the specified MA (MAName) will be returned.
* _MAName_ - (optional) the name of the MA to return the DN from if '[DN]' is specified in 'ExtractValueFromAttribute'. If the 'ExtractValueFromAttribute' is not set to '[DN]', then this value is not used.
If no metaverse object is found, the input value is returned.

See more under [sample rules|Sample Rules].
