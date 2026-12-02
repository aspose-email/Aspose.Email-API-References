---
title: RecurrenceRule.BySecond
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets the seconds within a minute the occurrences fall on the iCalendar BYSECOND rule part
type: docs
weight: 70
url: /net/aspose.email.calendar.recurrences/recurrencerule/bysecond/
---
## RecurrenceRule.BySecond property

Gets the seconds within a minute the occurrences fall on (the iCalendar BYSECOND rule part).

```csharp
public ByNumberCollection BySecond { get; }
```

### Property Value

A [`ByNumberCollection`](../../bynumbercollection/) that accepts values from 0 to 59.

## Remarks

Adding seconds to a rule whose frequency is coarser than a second widens the set of occurrences, so a daily rule with two seconds listed produces two occurrences a day.

### See Also

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


