# Transforms element
The Transforms elements can exist one time under the each [source value|Source] and under the [target|Target] value. It holds a number of transforms (see below) that is applied to either the source or the target value (before being written). A transform function could be to uppercase a string value before writing it to the [target|Target] attribute value.

Values can be transformed before leaving the [source|Source] and before being applied to the [target|Target]. This means that for each [flow rule|FlowRule], you can have two transform scopes/collections.

Besides using the value of the specified source attribute, the different transform function may require additional configuration. For information on how to configure the different transforms, see the individual transform functions below.

The following transforms are supported -

* [Base64ToGUID](transform-base64toguid)
* [FormatDate]
* [IsBeforeOrAfter]
* [IsBitNotSet]
* [IsBitSet]
* [LookupMVValue]
* [PadLeft]
* [PadRight]
* [RegexIsMatch]
* [RegexReplace]
* [RegexSelect]
* [Replace]
* [ReplaceAfter]
* [ReplaceBefore]
* [SetBit]
* [SIDToString]
* [Substring]
* [ToLower]
* [ToUpper]
* [Trim]
* [TrimEnd]
* [TrimStart]

## Have an idea or request?
The idea is to expand the transforms included to make this framework really comprehensive, so I would very much like to hear from you if you are missing a transform or have an idea for a generic transform that may simplify some flow rules.
