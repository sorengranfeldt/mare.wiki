This transform returns a substring with the 'CharactersToGet' leftmost characters from the source. If there are less characters in the string/source than the specified number, the entire source is returned.

```xml
<Transform xsi:type="LeftString" CharactersToGet="7" />
```

This transform has one parameter -

* _CharactersToGet_ - The number of characters from the left to get. 