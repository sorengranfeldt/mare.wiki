# RegexIsMatch
This transform will do a regular expression match on the source value and return the value from either TrueValue or FalseValue depending on the result of the match.

```xml
<Transform xsi:type="RegexIsMatch" Pattern="CN\=ActiveUsers" TrueValue="Active" FalseValue="Inactive" />
```

This transform has three parameters.

* _Pattern_ - this is the regular expression pattern to match
* _TrueValue_ - value to return if there is a match (only text constant)
* _FalseValue_ - value to return if there is a match (only text constant)

See more under [sample rules|Sample Rules].