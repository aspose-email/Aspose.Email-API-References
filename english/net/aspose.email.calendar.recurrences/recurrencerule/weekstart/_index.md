---
title: RecurrenceRule.WeekStart
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets or sets the day a week starts on
type: docs
weight: 170
url: /net/aspose.email.calendar.recurrences/recurrencerule/weekstart/
---
## RecurrenceRule.WeekStart property

Gets or sets the day a week starts on.

```csharp
public DayOfWeek WeekStart { get; set; }
```

### Property Value

A DayOfWeek value; the default is Monday.

## Remarks

This value is written to the iCalendar WKST rule part. It matters for a weekly rule whose [`Interval`](../interval/) is greater than one, and for [`ByWeekNo`](../byweekno/), because both count weeks from this day.

### See Also

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


