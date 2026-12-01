---
title: CalendarRecurrence.RRules
second_title: Aspose.Email for .NET API Reference
description: CalendarRecurrence property. Gets the rules that generate the occurrences of the series the iCalendar RRULE parts
type: docs
weight: 80
url: /net/aspose.email.calendar.recurrences/calendarrecurrence/rrules/
---
## CalendarRecurrence.RRules property

Gets the rules that generate the occurrences of the series (the iCalendar RRULE parts).

```csharp
public RecurrenceRuleCollection RRules { get; }
```

### Property Value

A [`RecurrenceRuleCollection`](../../recurrencerulecollection/), which is empty for a new recurrence.

## Remarks

Add a rule with [`Add`](../../recurrencerulecollection/add/), which returns the new rule ready to be configured. A recurrence may carry several rules, and their occurrences are combined.

### See Also

* class [RecurrenceRuleCollection](../../recurrencerulecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


