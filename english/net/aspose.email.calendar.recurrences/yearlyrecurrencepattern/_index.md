---
title: Class YearlyRecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.YearlyRecurrencePattern class. Represents a recurrence pattern of yearly recurrence type an event that repeats on a day of a given month
type: docs
weight: 780
url: /net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/
---
## YearlyRecurrencePattern class

Represents a recurrence pattern of yearly recurrence type: an event that repeats on a day of a given month.

```csharp
public class YearlyRecurrencePattern : RecurrencePattern
```

## Constructors

| Name | Description |
| --- | --- |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor)() | Initializes a new instance of the `YearlyRecurrencePattern` class with no month and no day selected. |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor_2)(int, CalendarMonth) | Initializes a new instance of the `YearlyRecurrencePattern` class that repeats on a day picked by date. |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor_1)(CalendarDay, CalendarMonth, DayPosition) | Initializes a new instance of the `YearlyRecurrencePattern` class that repeats on a day picked by its position in the month. |

## Properties

| Name | Description |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Gets or sets the date the recurrence ends on. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Gets or sets the number of recurrence units between two occurrences. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Gets or sets the number of occurrences after which the recurrence ends. |
| [StartDay](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startday/) { get; set; } | Gets or sets the day of the week the event falls on. |
| [StartMonth](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startmonth/) { get; set; } | Gets or sets the month the event falls in. |
| [StartOffset](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startoffset/) { get; set; } | Gets or sets the day of the month the event falls on. |
| [StartPosition](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startposition/) { get; set; } | Gets or sets which occurrence of [`StartDay`](./startday/) within the month the event falls on. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Gets or sets the day a week starts on. |

## Methods

| Name | Description |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Returns a string that represents the current object. |

## Remarks

[`StartMonth`](./startmonth/) says which month the event falls in, and the day within that month is picked in one of two mutually exclusive ways:

* By date, through [`StartOffset`](./startoffset/): the 1st of January, or the 2nd day from the end of December.
* By position, through [`StartPosition`](./startposition/) and [`StartDay`](./startday/): the last Thursday of November.

This pattern suits anniversaries and public holidays, both the fixed ones and those that fall on a given weekday.

## Examples

This example shows both ways of picking the day.

[C#]

```csharp
// Every 1 January
appointment.Recurrence = new YearlyRecurrencePattern(1, CalendarMonth.January);

// The last Thursday of every November
appointment.Recurrence = new YearlyRecurrencePattern(
    CalendarDay.Thursday, CalendarMonth.Novemeber, DayPosition.Last);
```

### See Also

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


