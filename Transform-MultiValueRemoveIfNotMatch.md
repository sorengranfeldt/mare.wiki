This transform removes any entries from a multivalue that do not match the specified regular expression.

```xml
<Transform xsi:type="MultiValueRemoveIfNotMatch" Pattern="^smtp\:" />
```

This transform has one parameter -

* _Pattern_ - The text used to separate each value from the multivalue.