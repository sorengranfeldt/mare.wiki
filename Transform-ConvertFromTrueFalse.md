This transform can be used convert a boolean value to another true/false value.

```xml
<Transform xsi:type="ConvertFromTrueFalse" TrueValue="514" FalseValue="512" MissingValue="514" />
<Transform xsi:type="ConvertFromTrueFalse" TrueValue="Enabled" FalseValue="Disabled" MissingValue="Unknown State" />
```

This transform has three parameters -

* _TrueValue_ - The value to return if the source is True.
* _FalseValue_ - The value to return if the source is False.
* _MissingValue_ - The value to return if the source is null or otherwise missing.