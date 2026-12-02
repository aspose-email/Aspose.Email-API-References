---
title: Enum DayPosition
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.DayPosition enum. Specifies which occurrence of a day within an interval a recurrence falls on typically within a month
type: docs
weight: 700
url: /net/aspose.email.calendar.recurrences/dayposition/
---
## DayPosition enumeration

Specifies which occurrence of a day within an interval a recurrence falls on, typically within a month.

```csharp
public enum DayPosition
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No position is set. |
| First | `1` | First occurrence found in a given interval. |
| Second | `2` | Second occurrence found in a given interval. |
| Third | `3` | Third occurrence found in a given interval. |
| Fourth | `4` | Fourth occurrence found in a given interval. |
| Last | `5` | Last occurrence found in a given interval. |

## Remarks

The position picks one occurrence out of the several that a day of the week has in the interval. Paired with a [`CalendarDay`](../calendarday/), it expresses patterns such as "the second Tuesday of the month" or "the last working day of the year".

Use this enumeration with [`StartPosition`](../monthlyrecurrencepattern/startposition/) and [`StartPosition`](../yearlyrecurrencepattern/startposition/).

## Examples

This example repeats an event on the second Tuesday of every month.

[C#]

```csharp
appointment.Recurrence = new MonthlyRecurrencePattern(
    DayPosition.Second, CalendarDay.Tuesday, 1);
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


