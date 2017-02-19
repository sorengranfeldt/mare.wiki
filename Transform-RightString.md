This transform returns a substring with the 'CharactersToGet' rightmost characters from the source. If there are less characters in the string/source than the specified number, the entire source is returned.

```xml
<Transform xsi:type="Replace" OldValue="Mr." NewValue="Sir" />
```

This transform has one parameter -

* _CharactersToGet_ - The number of characters from the right to get. 
