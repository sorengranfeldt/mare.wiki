This transform adds seconds, minutes, hours, days, months and years to date/time. You can specify multiple parameters to match your adding needs. Also, specify negative numbers to subtract time.

```xml
<Transform xsi:type="DateTimeAdd" AddSeconds="4" />
<Transform xsi:type="DateTimeAdd" AddDays="-1" />
<Transform xsi:type="DateTimeAdd" AddDays="1" AddMonths="1" />
```

This transform has six parameters.

* _AddSeconds_ - Adds the amount of seconds to input datetime
* _AddMinutes_ - Adds the amount of minutes to input datetime
* _AddHours_ - Adds the amount of hours to input datetime
* _AddDays_ - Adds the amount of days to input datetime
* _AddMonths_ - Adds the amount of months to input datetime
* _AddYears_ - Adds the amount of years to input datetime

The example below imports and converts whenCreated from Active Directory and adds two months and an day -

```xml
<FlowRule Name="WhenCreated" Direction="Import" xsi:type="FlowRule">
	<SourceExpression>
		<Source Name="whenCreated" xsi:type="Attribute">
			<Transforms>
				<Transform xsi:type="FormatDate" DateType="DateTime" FromFormat="yyyyMMddHHmmss.0Z" ToFormat="yyyy-MM-dd HH:mm:ss"/>
				<Transform xsi:type="DateTimeAdd" AddMonths="2" AddDays="1" />
				<Transform xsi:type="FormatDate" DateType="BestGuess" ToFormat="yyyy-MM-dd HH:mm:ss"/>
			</Transforms>
		</Source>
	</SourceExpression>
	<Target Name="whenCreatedAD" ActionOnNullSource="Delete" />
</FlowRule>
```

_This transform is available from version 1.1.2158 and on_