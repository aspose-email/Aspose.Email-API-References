---
title: RecurrenceRule.Until
second_title: Aspose.Email for .NET API Reference
description: RecurrenceRule property. Gets or sets the date the recurrence ends on
type: docs
weight: 160
url: /net/aspose.email.calendar.recurrences/recurrencerule/until/
---
## RecurrenceRule.Until property

Gets or sets the date the recurrence ends on.

```csharp
public DateTime Until { get; set; }
```

### Property Value

The last date an occurrence may fall on; the default is MaxValue.

## Remarks

Setting this property also sets [`EndType`](../endtype/) to Until. It is written to the iCalendar UNTIL rule part, which cannot appear together with COUNT, so assigning [`Count`](../count/) afterwards replaces this way of ending the rule.

### See Also

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


