# Substring
This transform extract a substring from the value. The substring starts at a specified character position and has a specified length. If the desired length is longer than the value, the entire string is returned.

```xml
<Transform xsi:type="Substring" StartIndex="0" Length="10" />
```

This transform has two parameters.

* _StartIndex_ - The zero-based starting character position of a substring in this instance
* _Length_ - The number of characters in the substring

See more under [sample rules|Sample Rules].

