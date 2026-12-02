---
title: RecurrenceRule.ByMonthDay
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets the days of the month the occurrences fall on the iCalendar BYMONTHDAY rule part
type: docs
weight: 60
url: /net/aspose.email.calendar.recurrences/recurrencerule/bymonthday/
---
## RecurrenceRule.ByMonthDay property

Gets the days of the month the occurrences fall on (the iCalendar BYMONTHDAY rule part).

```csharp
public ByNumberCollection ByMonthDay { get; }
```

### Property Value

A [`ByNumberCollection`](../../bynumbercollection/) that accepts values from 1 to 31, or from -1 to -31 to count back from the end of the month.

## Remarks

A day that a given month does not have is skipped, so 31 produces no occurrence in February.

### See Also

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


