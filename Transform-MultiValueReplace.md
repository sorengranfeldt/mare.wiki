This transform returns a new string in which all occurrences of a specified string in the current instance are replaced with another specified string. The replacement is done for every non-null value in the multivalue attribute.

```xml
<Transform xsi:type="Replace" OldValue="Mr." NewValue="Sir" />
```

This transform has two parameters.

* _OldValue_ - The string to be replaced. 
* _NewValue_ - The string to replace all occurrences of oldValue. 

_Available from version 1.2.2626 and on_