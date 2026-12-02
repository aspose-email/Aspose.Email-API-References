---
title: MonthlyRecurrencePattern.StartOffset
second_title: Aspose.Email for .NET API Reference
description: MonthlyRecurrencePattern property. Gets or sets the day of the month the event falls on
type: docs
weight: 30
url: /net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/startoffset/
---
## MonthlyRecurrencePattern.StartOffset property

Gets or sets the day of the month the event falls on.

```csharp
public int StartOffset { get; set; }
```

### Property Value

The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month; 0 means that the day is picked by [`StartPosition`](../startposition/) and [`StartDay`](../startday/) instead.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | The value assigned is less than -31 or greater than 31. |

## Remarks

A month that is shorter than the chosen day has no occurrence, so the 31st produces an event in seven months of the year only. Use -1 for the last day of every month.

### See Also

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


