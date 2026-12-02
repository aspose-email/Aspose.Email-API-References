---
title: CalendarRecurrence.ExRules
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence property. Gets the rules that take occurrences out of the series the iCalendar EXRULE parts
type: docs
weight: 60
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/exrules/
---
## CalendarRecurrence.ExRules property

Gets the rules that take occurrences out of the series (the iCalendar EXRULE parts).

```csharp
public RecurrenceRuleCollection ExRules { get; }
```

### Property Value

A [`RecurrenceRuleCollection`](../../recurrencerulecollection/), which is empty for a new recurrence.

## Remarks

An exception rule removes the dates it generates from those produced by [`RRules`](../rrules/), which is how a pattern such as "every day except the first of the month" is expressed. EXRULE is deprecated in RFC 5545, so prefer [`ExDates`](../exdates/) where the dates are known.

### See Also

* class [RecurrenceRuleCollection](../../recurrencerulecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


