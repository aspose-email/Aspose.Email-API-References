---
title: CalendarRecurrence.FromiCalendar
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence method. Creates a recurrence from an iCalendar recurrence pattern
type: docs
weight: 20
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/fromicalendar/
---
## CalendarRecurrence.FromiCalendar method

Creates a recurrence from an iCalendar recurrence pattern.

```csharp
public static CalendarRecurrence FromiCalendar(string pattern)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pattern | String | The iCalendar text to parse, which may hold DTSTART, RRULE, EXRULE, RDATE and EXDATE lines. |

### Return Value

The [`CalendarRecurrence`](../) the text describes.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *pattern* is `null`. |

## Remarks

This method does the same as [`CalendarRecurrence`](../calendarrecurrence/) and reads better where a recurrence is built in one expression.

### See Also

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


