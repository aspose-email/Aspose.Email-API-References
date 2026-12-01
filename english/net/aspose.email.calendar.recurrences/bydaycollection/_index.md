---
title: Class ByDayCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.ByDayCollection class. Represents a collection of ByDay objects
type: docs
weight: 630
url: /net/aspose.email.calendar.recurrences/bydaycollection/
---
## ByDayCollection class

Represents a collection of [`ByDay`](../byday/) objects.

```csharp
public class ByDayCollection : Collection<ByDay>
```

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add)(ByDay) | Adds a [`ByDay`](../byday/) to the collection. |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add_2)(DayOfWeek) | Creates a [`ByDay`](../byday/) that represents all occurrences of the specified day of the week and adds it to the collection. |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add_1)(int, DayOfWeek) | Creates a [`ByDay`](../byday/) for the specified occurrence of a day of the week and adds it to the collection. |
| [Contains](../../aspose.email.calendar.recurrences/bydaycollection/contains/#contains_1)(DayOfWeek) | Returns a value indicating whether the specified day of the week is present in the collection. |

## Remarks

Corresponds to the BYDAY part of the recurrence rule.

The BYDAY rule specifies a list of days of the week for a monthly or yearly recurrence rule.

For each day of the week, a specific Nth occurrence or all occurrences can be specified.

Take the collection from [`ByDay`](../recurrencerule/byday/) and add items to it with one of the `Add` overloads.

## Examples

This example repeats an event on the last Friday of every month.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Monthly;
rule.ByDay.Add(-1, DayOfWeek.Friday);
```

### See Also

* class [ByDay](../byday/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


