---
title: Class DateCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.DateCollection class. Represents a collection of DateTime values
type: docs
weight: 690
url: /net/aspose.email.calendar.recurrences/datecollection/
---
## DateCollection class

Represents a collection of DateTime values.

```csharp
public class DateCollection : List<DateTime>
```

## Remarks

Corresponds to the RDATE and EXDATE parts of a recurrence pattern, which list individual dates rather than describe a rule. [`RDates`](../calendarrecurrence/rdates/) holds the dates to add to the series and [`ExDates`](../calendarrecurrence/exdates/) the ones to leave out of it.

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available. The collection cannot be created directly; take it from the property of [`CalendarRecurrence`](../calendarrecurrence/) you need.

## Examples

This example leaves one date out of a daily series.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Daily;
recurrence.ExDates.Add(new DateTime(2026, 11, 3));
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


