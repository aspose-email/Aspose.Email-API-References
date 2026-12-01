---
title: Enum CalendarDay
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.CalendarDay enum. Represents the day of the week a recurrence falls on
type: docs
weight: 650
url: /net/aspose.email.calendar.recurrences/calendarday/
---
## CalendarDay enumeration

Represents the day of the week a recurrence falls on.

```csharp
public enum CalendarDay
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No day is set. |
| Monday | `1` | Monday. |
| Tuesday | `2` | Tuesday. |
| Wednesday | `3` | Wednesday. |
| Thursday | `4` | Thursday. |
| Friday | `5` | Friday. |
| Saturday | `6` | Saturday. |
| Sunday | `7` | Sunday. |
| Day | `8` | Represents all days of the week: SU,MO,TU,WE,TH,FR,SA. |
| WeekDay | `9` | Represents the weekdays of the week: MO,TU,WE,TH,FR. |
| WeekendDay | `10` | Represents the weekend days of the week: SU,SA. |

## Remarks

Besides the seven weekdays, the enumeration has three collective values — Day, WeekDay and WeekendDay — which stand for a group of days rather than a single one. They are what makes a pattern such as "the last working day of the month" possible.

Use this enumeration with [`StartDays`](../weeklyrecurrencepattern/startdays/), [`StartDay`](../monthlyrecurrencepattern/startday/), [`StartDay`](../yearlyrecurrencepattern/startday/) and [`WeekStart`](../recurrencepattern/weekstart/).

## Examples

This example repeats an event on every working day for four weeks.

[C#]

```csharp
var pattern = new WeeklyRecurrencePattern(4);
pattern.StartDays = new[] { CalendarDay.WeekDay };
appointment.Recurrence = pattern;
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


