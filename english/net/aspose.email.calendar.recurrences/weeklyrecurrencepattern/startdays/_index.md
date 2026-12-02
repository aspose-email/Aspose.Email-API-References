---
title: WeeklyRecurrencePattern.StartDays
second_title: Aspose.Email for .NET API Reference
description: WeeklyRecurrencePattern property. Gets or sets the days of the week the event falls on
type: docs
weight: 20
url: /net/aspose.email.calendar.recurrences/weeklyrecurrencepattern/startdays/
---
## WeeklyRecurrencePattern.StartDays property

Gets or sets the days of the week the event falls on.

```csharp
public CalendarDay[] StartDays { get; set; }
```

### Property Value

An array of [`CalendarDay`](../../calendarday/) values, or `null` to repeat on the day of the week of the first occurrence.

## Remarks

The days are written to the iCalendar BYDAY property. A collective value such as WeekDay replaces the rest of the array, since it already stands for a group of days.

### See Also

* enum [CalendarDay](../../calendarday/)
* class [WeeklyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../weeklyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


