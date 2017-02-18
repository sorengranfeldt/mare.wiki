# ReplaceBefore
This transform removes everything up to the first occurrence of the specified string in _IndexOf_ and inserts the value from _ReplaceValue_ instead.

```xml
<Transform xsi:type="ReplaceBefore" IndexOf="FindThis" ReplaceValue="Mr." />
```

This transform has two parameters.

* _IndexOf_ - The string to find (first occurrence). 
* _ReplaceValue_ - The string to inserted before the text in IndexOf. 

See more under [sample rules|Sample Rules].