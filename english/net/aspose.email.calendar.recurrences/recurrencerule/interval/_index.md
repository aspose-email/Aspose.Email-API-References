---
title: RecurrenceRule.Interval
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets or sets the number of frequency units between two occurrences
type: docs
weight: 150
url: /net/aspose.email.calendar.recurrences/recurrencerule/interval/
---
## RecurrenceRule.Interval property

Gets or sets the number of frequency units between two occurrences.

```csharp
public int Interval { get; set; }
```

### Property Value

A positive number, for example 2 with a weekly frequency for every second week; the default is 1.

### Exceptions

| exception | condition |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | The value assigned is less than or equal to zero. |

## Remarks

The interval is written to the iCalendar INTERVAL rule part and is counted in the unit given by [`Frequency`](../frequency/).

### See Also

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


