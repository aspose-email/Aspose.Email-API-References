---
title: RecurrenceRule.ByWeekNo
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets the weeks of the year the occurrences fall in the iCalendar BYWEEKNO rule part
type: docs
weight: 90
url: /net/aspose.email.calendar.recurrences/recurrencerule/byweekno/
---
## RecurrenceRule.ByWeekNo property

Gets the weeks of the year the occurrences fall in (the iCalendar BYWEEKNO rule part).

```csharp
public ByNumberCollection ByWeekNo { get; }
```

### Property Value

A [`ByNumberCollection`](../../bynumbercollection/) that accepts values from 1 to 53, or from -1 to -53 to count back from the end of the year.

## Remarks

Which week is the first one depends on [`WeekStart`](../weekstart/). This rule part is only valid for a yearly frequency.

### See Also

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


