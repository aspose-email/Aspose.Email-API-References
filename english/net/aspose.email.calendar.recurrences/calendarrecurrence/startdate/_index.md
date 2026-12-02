---
title: CalendarRecurrence.StartDate
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence property. Gets or sets the date the series starts from
type: docs
weight: 90
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/startdate/
---
## CalendarRecurrence.StartDate property

Gets or sets the date the series starts from.

```csharp
public DateTime StartDate { get; set; }
```

### Property Value

The date and time of the first occurrence, written to the iCalendar DTSTART property.

## Remarks

This property must be set before occurrences can be generated, since the rules are relative to it. The `GenerateOccurrences` overloads throw an [`AsposeException`](../../../aspose.email/asposeexception/) while it is unset.

### See Also

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


