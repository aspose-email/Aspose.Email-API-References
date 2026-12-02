---
title: Class RecurrenceRuleCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.RecurrenceRuleCollection class. Represents a collection of RecurrenceRule objects
type: docs
weight: 760
url: /net/aspose.email.calendar.recurrences/recurrencerulecollection/
---
## RecurrenceRuleCollection class

Represents a collection of [`RecurrenceRule`](../recurrencerule/) objects.

```csharp
public class RecurrenceRuleCollection : Collection<RecurrenceRule>
```

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/recurrencerulecollection/add/#add)() | Creates a new [`RecurrenceRule`](../recurrencerule/), adds it to the collection and returns it. |
| [Add](../../aspose.email.calendar.recurrences/recurrencerulecollection/add/#add_1)(RecurrenceRule) | Adds an existing [`RecurrenceRule`](../recurrencerule/) to the collection. |

## Remarks

Corresponds to a collection of RRULE or EXRULE parts of a recurrence pattern.

[`RRules`](../calendarrecurrence/rrules/) holds the rules that generate the occurrences of a series, and [`ExRules`](../calendarrecurrence/exrules/) the rules that take occurrences out of it. The collection is taken from the property of [`CalendarRecurrence`](../calendarrecurrence/) you need.

## Examples

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Weekly;
rule.Interval = 2;
```

### See Also

* class [RecurrenceRule](../recurrencerule/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


