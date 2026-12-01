---
title: YearlyRecurrencePattern.StartOffset
second_title: Aspose.Email for .NET API Reference
description: YearlyRecurrencePattern property. Gets or sets the day of the month the event falls on
type: docs
weight: 40
url: /net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/startoffset/
---
## YearlyRecurrencePattern.StartOffset property

Gets or sets the day of the month the event falls on.

```csharp
public int StartOffset { get; set; }
```

### Property Value

The day of the month, from 1 to 31, or from -1 to -31 to count back from the end of the month; 0 means that the day is picked by [`StartPosition`](../startposition/) and [`StartDay`](../startday/) instead.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | The value assigned is less than -31 or greater than 31, or [`StartPosition`](../startposition/) or [`StartDay`](../startday/) has already been set. |

## Remarks

A month that is shorter than the chosen day has no occurrence, so 30 February never produces an event.

### See Also

* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


