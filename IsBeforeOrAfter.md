# IsBeforeOrAfter
This transform can be used to examine whether a date is before or after today (current date/time). The transform will return either true or false depending.

```xml
<Transform xsi:type="IsBeforeOrAfter" AddHours="0" AddDays="-1" AddMonths="0" Relativity="After"/>
```

This transform has four parameter -

* _AddHours_ - Number of hours to add or subtract from date value before compared to current date/time. If you want to subtract hours, specify a negative number.
* _AddDays_ - Number of days to add or subtract from date value before compared to current date/time. If you want to subtract days, specify a negative number.
* _AddMonths_ - Number of months to add or subtract from date value before compared to current date/time. If you want to subtract months, specify a negative number.
* _Relativity_ - Specify either 'Before' or 'After' to have the transform check if the current date/time is before or after the date.

See more under [sample rules|Sample Rules].

