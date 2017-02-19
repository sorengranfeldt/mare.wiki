This transform removes any entries from a multivalue that do not match the specified regular expression.

```xml
<Transform xsi:type="MultiValueRemoveIfNotMatch" Pattern="^smtp\:" />
```

This transform has one parameter -

* _Pattern_ - any values not matching this regular expression pattern are removed.