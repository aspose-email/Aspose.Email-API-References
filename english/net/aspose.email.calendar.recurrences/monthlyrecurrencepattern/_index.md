---
title: Class MonthlyRecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.MonthlyRecurrencePattern class. Represents a recurrence pattern of monthly recurrence type an event that repeats on a day of the month
type: docs
weight: 730
url: /net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/
---
## MonthlyRecurrencePattern class

Represents a recurrence pattern of monthly recurrence type: an event that repeats on a day of the month.

```csharp
public class MonthlyRecurrencePattern : RecurrencePattern
```

## Constructors

| Name | Description |
| --- | --- |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor)() | Initializes a new instance of the `MonthlyRecurrencePattern` class with no day selected. |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor_2)(int, int) | Initializes a new instance of the `MonthlyRecurrencePattern` class that repeats on a day picked by date. |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor_1)(DayPosition, CalendarDay, int) | Initializes a new instance of the `MonthlyRecurrencePattern` class that repeats on a day picked by its position in the month. |

## Properties

| Name | Description |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Gets or sets the date the recurrence ends on. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Gets or sets the number of recurrence units between two occurrences. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Gets or sets the number of occurrences after which the recurrence ends. |
| [StartDay](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startday/) { get; set; } | Gets or sets the day of the week the event falls on. |
| [StartOffset](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startoffset/) { get; set; } | Gets or sets the day of the month the event falls on. |
| [StartPosition](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startposition/) { get; set; } | Gets or sets which occurrence of [`StartDay`](./startday/) within the month the event falls on. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Gets or sets the day a week starts on. |

## Methods

| Name | Description |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Returns a string that represents the current object. |

## Remarks

A monthly pattern picks its day in one of two ways, and the two are mutually exclusive:

* By date, through [`StartOffset`](./startoffset/): the 15th of the month, or the 2nd from its end.
* By position, through [`StartPosition`](./startposition/) and [`StartDay`](./startday/): the second Tuesday, or the last working day.

[`Interval`](../recurrencepattern/interval/) says how many months lie between two occurrences, so an interval of three gives a quarterly event.

## Examples

This example shows both ways of picking the day.

[C#]

```csharp
// The 15th of every month
appointment.Recurrence = new MonthlyRecurrencePattern(15, 1);

// The last Friday of every third month
appointment.Recurrence = new MonthlyRecurrencePattern(
    DayPosition.Last, CalendarDay.Friday, 3);
```

### See Also

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


