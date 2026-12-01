---
title: RecurrencePattern.WeekStart
second_title: Aspose.Email for .NET API Reference
description: RecurrencePattern property. Gets or sets the day a week starts on
type: docs
weight: 40
url: /net/aspose.email.calendar.recurrences/recurrencepattern/weekstart/
---
## RecurrencePattern.WeekStart property

Gets or sets the day a week starts on.

```csharp
public CalendarDay WeekStart { get; set; }
```

### Property Value

A [`CalendarDay`](../../calendarday/) value; the default is Monday.

## Remarks

This value is written to the iCalendar WKST property. It changes which occurrences a weekly pattern with an interval greater than one produces, because the weeks to skip are counted from this day.

### See Also

* enum [CalendarDay](../../calendarday/)
* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


