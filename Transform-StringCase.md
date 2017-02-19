This transform  changes the casing of a string based on the current or specified culture.

```xml
<Transform xsi:type="StringCase" Cultures="en-US" CaseType="TitleCase" />
```

This transform has two parameters.

* _Culture_ - Specifies the short name of the culture to use for the casing action (see more on [cultures here](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx))
* _CaseType_ - The casing action to perform. Should be either '_Lowercase_', '_Uppercase_' or '_TitleCase_'. 
For more information on the title casing, please refer to [MSDN](https://msdn.microsoft.com/en-us/library/system.globalization.textinfo.totitlecase.aspx)

