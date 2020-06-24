This transform extract a word from the value. The Word function returns a word contained within a string, based on parameters describing the delimiters to use and the word number to return.

```xml
<Transform xsi:type="Word" Number="1" Delimiters=" ,;" />
```

This transform has two parameters.

* _Number_ - The zero-based number identifying which word number should be returned.
* _Delimiters_ - A string representing the delimiters that should be used to identify words.
