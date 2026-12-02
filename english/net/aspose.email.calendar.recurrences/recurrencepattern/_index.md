---
title: Class RecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.RecurrencePattern class. Represents a recurrence pattern the rule by which an event repeats
type: docs
weight: 740
url: /net/aspose.email.calendar.recurrences/recurrencepattern/
---
## RecurrencePattern class

Represents a recurrence pattern: the rule by which an event repeats.

```csharp
public abstract class RecurrencePattern
```

## Properties

| Name | Description |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Gets or sets the date the recurrence ends on. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Gets or sets the number of recurrence units between two occurrences. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Gets or sets the number of occurrences after which the recurrence ends. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Gets or sets the day a week starts on. |

## Methods

| Name | Description |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Returns a string that represents the current object. |
| [explicit operator](../../aspose.email.calendar.recurrences/recurrencepattern/op_explicit/) | Converts the string representation of a recurrence rule in iCalendar format to a `RecurrencePattern`. |

## Remarks

This abstract class holds the settings every pattern has — how often it repeats and when it stops. Do not instantiate it directly; use the derived class that matches the frequency you need:

* [`DailyRecurrencePattern`](../dailyrecurrencepattern/) for an event that repeats every day or every few days.
* [`WeeklyRecurrencePattern`](../weeklyrecurrencepattern/) for an event that repeats on given days of the week.
* [`MonthlyRecurrencePattern`](../monthlyrecurrencepattern/) for an event that repeats on a day of the month.
* [`YearlyRecurrencePattern`](../yearlyrecurrencepattern/) for an event that repeats on a day of a given month.

A pattern ends either on [`EndDate`](./enddate/) or after [`Occurs`](./occurs/) occurrences; set one of the two, not both. Assign the pattern to [`Recurrence`](../../aspose.email.calendar/appointment/recurrence/) to turn a single event into a series, where [`StartDate`](../../aspose.email.calendar/appointment/startdate/) defines the first occurrence.

[`ToString`](./tostring/) renders the pattern as an iCalendar RRULE, and the explicit conversion from String parses one back.

## Examples

This example repeats a meeting every second week, ten times in all.

[C#]

```csharp
appointment.Recurrence = new WeeklyRecurrencePattern(10, 2);

// RRULE:FREQ=WEEKLY;COUNT=10;INTERVAL=2;WKST=MO
Console.WriteLine(appointment.Recurrence.ToString());
```

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


