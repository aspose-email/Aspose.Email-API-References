---
title: RecurrenceRule.Count
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets or sets the number of occurrences after which the recurrence ends
type: docs
weight: 110
url: /net/aspose.email.calendar.recurrences/recurrencerule/count/
---
## RecurrenceRule.Count property

Gets or sets the number of occurrences after which the recurrence ends.

```csharp
public int Count { get; set; }
```

### Property Value

A positive number of occurrences, counting the first one.

### Exceptions

| exception | condition |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | The value assigned is less than or equal to zero. |

## Remarks

Setting this property also sets [`EndType`](../endtype/) to Count. It is written to the iCalendar COUNT rule part, which cannot appear together with UNTIL, so assigning [`Until`](../until/) afterwards replaces this way of ending the rule.

### See Also

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


