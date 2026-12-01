---
title: Class WeeklyRecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.WeeklyRecurrencePattern class. Represents a recurrence pattern of weekly recurrence type an event that repeats on given days of the week
type: docs
weight: 770
url: /net/aspose.email.calendar.recurrences/weeklyrecurrencepattern/
---
## WeeklyRecurrencePattern class

Represents a recurrence pattern of weekly recurrence type: an event that repeats on given days of the week.

```csharp
public class WeeklyRecurrencePattern : RecurrencePattern
```

## Constructors

| Name | Description |
| --- | --- |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_2)(DateTime) | Initializes a new instance of the `WeeklyRecurrencePattern` class that ends on the specified date. |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor)(int) | Initializes a new instance of the `WeeklyRecurrencePattern` class that ends after the specified number of occurrences. |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_3)(DateTime, int) | Initializes a new instance of the `WeeklyRecurrencePattern` class with the specified end date and interval. |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_1)(int, int) | Initializes a new instance of the `WeeklyRecurrencePattern` class with the specified number of occurrences and interval. |

## Properties

| Name | Description |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Gets or sets the date the recurrence ends on. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Gets or sets the number of recurrence units between two occurrences. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Gets or sets the number of occurrences after which the recurrence ends. |
| [StartDays](../../aspose.email.calendar.recurrences/weeklyrecurrencepattern/startdays/) { get; set; } | Gets or sets the days of the week the event falls on. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Gets or sets the day a week starts on. |

## Methods

| Name | Description |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Returns a string that represents the current object. |

## Remarks

Set [`StartDays`](./startdays/) to the days the event falls on and [`Interval`](../recurrencepattern/interval/) to the number of weeks between two repetitions. When [`StartDays`](./startdays/) is left unset, the event repeats on the day of the week its first occurrence falls on.

The collective values of [`CalendarDay`](../calendarday/), such as WeekDay, stand for a whole group of days and so cover the common case of an event on every working day.

## Examples

This example repeats a meeting every Monday and Thursday for eight weeks.

[C#]

```csharp
var pattern = new WeeklyRecurrencePattern(8);
pattern.StartDays = new[] { CalendarDay.Monday, CalendarDay.Thursday };
appointment.Recurrence = pattern;
```

### See Also

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


