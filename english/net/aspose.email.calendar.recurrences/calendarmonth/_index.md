---
title: Enum CalendarMonth
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.CalendarMonth enum. Represents the calendar month a yearly recurrence falls in
type: docs
weight: 660
url: /net/aspose.email.calendar.recurrences/calendarmonth/
---
## CalendarMonth enumeration

Represents the calendar month a yearly recurrence falls in.

```csharp
public enum CalendarMonth
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No month is set. |
| January | `1` | January. |
| February | `2` | February. |
| March | `3` | March. |
| April | `4` | April. |
| May | `5` | May. |
| June | `6` | June. |
| July | `7` | July. |
| August | `8` | August. |
| September | `9` | September. |
| October | `10` | October. |
| Novemeber | `11` | November. |
| December | `12` | December. |

## Remarks

Use this enumeration with [`StartMonth`](../yearlyrecurrencepattern/startmonth/). The numeric values match the months as they are numbered in iCalendar, so January is 1 and December is 12.

## Examples

This example repeats an event on the first day of every January.

[C#]

```csharp
appointment.Recurrence = new YearlyRecurrencePattern(1, CalendarMonth.January);
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


