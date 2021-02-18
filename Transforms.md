The Transforms elements can exist one time under the each [source value](flow-rule) and under the [target](flow-rule) value. It holds a number of transforms (see below) that are applied to either the source or the target value (before being written). A transform function could be to uppercase a string value before writing it to the target attribute value.

Values can be transformed before leaving the source and/or before being applied to the target attribute. This means that for each [flow rule](Flow-rule), you can have two sets of transforms.

Besides using the value of the specified source attribute, the different transform function may require additional configuration and settings. For information on how to configure the different transforms, see the individual transform functions below.

The following transforms are supported -

## Binary handling
* [Base64ToGUID](Transform-Base64ToGuid)
* [Base64ToGUIDFormat](Base64ToGUIDFormat)
* [SIDToString](Transform-SIDToString)

## Date handling
* [FormatDate](Transform-FormatDate)
* [IsBeforeOrAfter](Transform-IsBeforeOrAfter)
* [ToFileTimeUTC](ToFileTimeUTC)

## Bit handling
* [IsBitNotSet](Transform-IsBitNotSet)
* [IsBitSet](Transform-IsBitSet)
* [SetBit](Transform-SetBit)

## Boolean handling
* [Not](Transform-Not)
* [ConvertFromTrueFalse](Transform-ConvertFromTrueFalse)

## Cross-reference handling
* [LookupMVValue](Transform-LookupMVValue)

## Regular expressions
* [RegexIsMatch](Transform-RegexIsMatch)
* [RegexReplace](Transform-RegexReplace)
* [RegexSelect](Transform-RegexSelect)

## String handling
* [LeftString](Transform-LeftString)
* [PadLeft](Transform-PadLeft)
* [PadRight](Transform-PadRight)
* [Replace](Transform-Replace)
* [ReplaceAfter](Transform-ReplaceAfter)
* [ReplaceBefore](Transform-ReplaceBefore)
* [RightString](Transform-RightString)
* [StringCase](Transform-StringCase)
* [StringFormat](Transform-StringFormat)
* [Substring](Transform-Substring)
* [ToLower](Transform-ToLower)
* [ToUpper](Transform-ToUpper)
* [Trim](Transform-Trim)
* [TrimEnd](Transform-TrimEnd)
* [TrimStart](Transform-TrimStart)
* [Word](Transform-Word)

## Multi-value handling
* [MultiValueConcatenate](Transform-MultiValueConcatenate)
* [MultiValueRemoveIfNotMatch](Transform-MultiValueRemoveIfNotMatch)
* [MultiValueRemoveIfMatch](Transform-MultiValueRemoveIfMatch)
* [MultiValueReplace](Transform-MultiValueReplace)

## Missing a transform?
The idea is to expand the available transforms included to make this framework really comprehensive, so I would very much like to hear from you if you are missing a transform or have an idea for a generic transform that could simplify some flow rules.