---
title: Class ByNumberCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.ByNumberCollection class. Represents a set of months weeks days hours minutes or seconds in a recurrence rule
type: docs
weight: 640
url: /net/aspose.email.calendar.recurrences/bynumbercollection/
---
## ByNumberCollection class

Represents a set of months, weeks, days, hours, minutes or seconds in a recurrence rule.

```csharp
public class ByNumberCollection : List<int>
```

## Methods

| Name | Description |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/bynumbercollection/add/#add)(int) | Adds a month, week, day, hour, minute or second to the collection. |
| [Add](../../aspose.email.calendar.recurrences/bynumbercollection/add/#add_2)(int[]) | Adds several months, weeks, days, hours, minutes or seconds to the collection at once. |

## Remarks

Corresponds to various BYXXX parts such as BYMONTH or BYMONTHDAY of a recurrence rule.

Most of the ByXXX properties of [`RecurrenceRule`](../recurrencerule/) are implemented as ByNumberCollection.

Each instance knows the range its time unit allows and rejects a value outside it, so a collection of months accepts 1 to 12 while a collection of minutes accepts 0 to 59. The collection cannot be created directly; take it from the property of [`RecurrenceRule`](../recurrencerule/) you need.

## Examples

This example repeats an event on the 1st and the 15th of January and July.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Yearly;
rule.ByMonth.Add(new[] { 1, 7 });
rule.ByMonthDay.Add(new[] { 1, 15 });
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


