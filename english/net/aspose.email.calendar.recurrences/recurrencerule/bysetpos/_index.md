---
title: RecurrenceRule.BySetPos
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets the positions within the set of occurrences that the other rule parts produce the iCalendar BYSETPOS rule part
type: docs
weight: 80
url: /net/aspose.email.calendar.recurrences/recurrencerule/bysetpos/
---
## RecurrenceRule.BySetPos property

Gets the positions within the set of occurrences that the other rule parts produce (the iCalendar BYSETPOS rule part).

```csharp
public ByNumberCollection BySetPos { get; }
```

### Property Value

A [`ByNumberCollection`](../../bynumbercollection/) that accepts values from 1 to 366, or from -1 to -366 to count back from the end of the set.

## Remarks

This rule part is applied last, after every other ByXXX part, which is what makes a pattern such as "the second-to-last working day of the month" possible.

### See Also

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


