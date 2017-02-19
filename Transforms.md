The Transforms elements can exist one time under the each [source value](flow-rule) and under the [target](flow-rule) value. It holds a number of transforms (see below) that are applied to either the source or the target value (before being written). A transform function could be to uppercase a string value before writing it to the target attribute value.

Values can be transformed before leaving the source and/or before being applied to the target attribute. This means that for each [flow rule](Flow-rule), you can have two sets of transforms.

Besides using the value of the specified source attribute, the different transform function may require additional configuration and settings. For information on how to configure the different transforms, see the individual transform functions below.

The following transforms are supported -

* [Base64ToGUID](Transform-Base64ToGuid)
* [FormatDate](Transform-FormatDate)
* [IsBeforeOrAfter](Transform-IsBeforeOrAfter)
* [IsBitNotSet](Transform-IsBitNotSet)
* [IsBitSet](Transform-IsBitSet)
* [LookupMVValue](Transform-LookupMVValue)
* [PadLeft](Transform-PadLeft)
* [PadRight](Transform-PadRight)
* [RegexIsMatch](Transform-RegexIsMatch)
* [RegexReplace](Transform-RegexReplace)
* [RegexSelect](Transform-RegexSelect)
* [Replace](Transform-Replace)
* [ReplaceAfter](Transform-ReplaceAfter)
* [ReplaceBefore](Transform-ReplaceBefore)
* [RightString](Transform-RightString)
* [LeftString](Transform-LeftString)
* [SetBit](Transform-SetBit)
* [SIDToString](Transform-SIDToString)
* [Substring](Transform-Substring)
* [ToLower](Transform-ToLower)
* [ToUpper](Transform-ToUpper)
* [Trim](Transform-Trim)
* [TrimEnd](Transform-TrimEnd)
* [TrimStart](Transform-TrimStart)

* [MultiValueConcatenate](Transform-MultiValueConcatenate)
* [MultiValueRemoveIfNotMatch](Transform-MultiValueRemoveIfNotMatch)

## Missing a transform?
The idea is to expand the available transforms included to make this framework really comprehensive, so I would very much like to hear from you if you are missing a transform or have an idea for a generic transform that could simplify some flow rules.