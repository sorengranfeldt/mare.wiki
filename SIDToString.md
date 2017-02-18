# SIDToString
Returns an uppercase Security Descriptor Definition Language (SDDL) string for the security identifier (SID) represented by this SecurityIdentifier object. Typically, this would be used to convert the objectSID from Active Directory to a string.

```xml
<Transform xsi:type="SIDToString" SIDType="AccountSid" />
```

This transform has one parameter -

* _SIDType_ - Specify 'AccountSid' to return a normal SID as a string. Specify 'AccountDomainSid' to return the account domain security identifier (SID) portion from the SID represented by the SecurityIdentifier object if the SID represents a Windows account SID, if available.

See more under [sample rules|Sample Rules].