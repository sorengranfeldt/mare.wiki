# PadRight
This transform returns a new string of a specified length in which the end of the current string is padded with spaces or with a specified Unicode character.

```xml
<Transform xsi:type="PadRight" TotalWidth="10" PaddingChar=" " />
```

This transform has two parameters.

* _TotalWidth_ - The number of characters in the resulting string, equal to the number of original characters plus any additional padding characters. 
* _PaddingChar_ - A Unicode padding character. 

See more under [sample rules|Sample Rules].
