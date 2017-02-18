# SetBit
This transform can be used set a bit on a source value (must be a number or a value that can be converted to a value).

```xml
<Transform xsi:type="SetBit" BitPosition="1" Value="True" />
<Transform xsi:type="SetBit" BitPosition="2" Value="False" />
```

This transform has two parameters -

* _BitPosition_ - The zero-based bit position to check.
* _Value_ - Specify 'True' to set the bit and specify 'False' to reset.

See more under [sample rules|Sample Rules].