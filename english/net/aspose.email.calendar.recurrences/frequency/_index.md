---
title: Enum Frequency
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.Frequency enum. Specifies the frequency of the recurrence rule the unit of time its interval is counted in
type: docs
weight: 720
url: /net/aspose.email.calendar.recurrences/frequency/
---
## Frequency enumeration

Specifies the frequency of the recurrence rule: the unit of time its interval is counted in.

```csharp
public enum Frequency
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No frequency is set, so the rule does not repeat. |
| Secondly | `1` | Occurrences repeat based on an interval of a second or more. |
| Minutely | `2` | Occurrences repeat based on an interval of a minute or more. |
| Hourly | `3` | Occurrences repeat based on an interval of an hour or more. |
| Daily | `4` | Occurrences repeat based on an interval of a day or more. |
| Weekly | `5` | Occurrences repeat based on an interval of a week or more. |
| Monthly | `6` | Occurrences repeat based on an interval of a month or more. |
| Yearly | `7` | Occurrences repeat based on an interval of a year or more. |

## Remarks

The frequency and the interval together say how often an event repeats: a frequency of Weekly with an interval of two means every second week.

The sub-daily frequencies Secondly, Minutely and Hourly are defined by RFC 5545 but are rarely supported by calendar applications.

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


