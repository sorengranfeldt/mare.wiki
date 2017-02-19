This transform removes any entries from a multivalue that match the specified regular expression.

```xml
<Transform xsi:type="MultiValueRemoveIfMatch" Pattern="^sip\:" />
```

This transform has one parameter -

* _Pattern_ - any values matching this regular expression pattern are removed.