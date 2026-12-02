---
title: RecurrencePattern.Interval
second_title: Aspose.Email for .NET API Reference
description: RecurrencePattern property. Gets or sets the number of recurrence units between two occurrences
type: docs
weight: 20
url: /net/aspose.email.calendar.recurrences/recurrencepattern/interval/
---
## RecurrencePattern.Interval property

Gets or sets the number of recurrence units between two occurrences.

```csharp
public int Interval { get; set; }
```

### Property Value

The interval in units of the frequency of the pattern, for example 2 for every second week, or -1 when no interval is set, which the calendar reads as every unit.

## Remarks

The unit depends on the derived class: days for [`DailyRecurrencePattern`](../../dailyrecurrencepattern/), weeks for [`WeeklyRecurrencePattern`](../../weeklyrecurrencepattern/), and so on.

### See Also

* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


