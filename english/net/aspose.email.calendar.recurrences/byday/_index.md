---
title: Class ByDay
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.ByDay class. Represents Nth occurrence or all occurrences of the specified day of the week
type: docs
weight: 620
url: /net/aspose.email.calendar.recurrences/byday/
---
## ByDay class

Represents Nth occurrence (or all occurrences) of the specified day of the week.

```csharp
public class ByDay
```

## Constructors

| Name | Description |
| --- | --- |
| [ByDay](byday/#constructor_1)(DayOfWeek) | Initializes a new instance of the `ByDay` class that represents all occurrences of the specified day of the week. |
| [ByDay](byday/#constructor)(int, DayOfWeek) | Initializes a new instance of the `ByDay` class that represents the specified occurrence of a day of the week. |

## Properties

| Name | Description |
| --- | --- |
| [DayOfWeek](../../aspose.email.calendar.recurrences/byday/dayofweek/) { get; set; } | Gets or sets the day of the week. |
| [IsAllOccurrences](../../aspose.email.calendar.recurrences/byday/isalloccurrences/) { get; } | Gets a value indicating whether this instance stands for every occurrence of its day of the week. |
| [NthOccurrence](../../aspose.email.calendar.recurrences/byday/nthoccurrence/) { get; set; } | Gets or sets the nth occurrence of the day of the week. |

## Remarks

Corresponds to one day of the week specified in the BYDAY part of a recurrence rule.

Can be used in a monthly or yearly recurrence rule to specify the Nth occurrence (or all occurrences) of the specified day of the week in a month or year.

BYDAY=MO represents all Mondays of the month or year. To represent all occurrences, set [`NthOccurrence`](./nthoccurrence/) to 0.

BYDAY=2MO represents the 2nd Monday in a month or year.

BYDAY=-1MO represents the last Monday of a month or year.

Instances are held in a [`ByDayCollection`](../bydaycollection/), which is what [`ByDay`](../recurrencerule/byday/) exposes.

## Examples

[C#]

```csharp
// Every Monday
var everyMonday = new ByDay(DayOfWeek.Monday);

// The second Tuesday of the period
var secondTuesday = new ByDay(2, DayOfWeek.Tuesday);

// The last Friday of the period
var lastFriday = new ByDay(-1, DayOfWeek.Friday);
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


