---
title: Class DailyRecurrencePattern
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.DailyRecurrencePattern class. Represents a recurrence pattern of daily recurrence type an event that repeats every day or every few days
type: docs
weight: 680
url: /net/aspose.email.calendar.recurrences/dailyrecurrencepattern/
---
## DailyRecurrencePattern class

Represents a recurrence pattern of daily recurrence type: an event that repeats every day or every few days.

```csharp
public class DailyRecurrencePattern : RecurrencePattern
```

## Constructors

| Name | Description |
| --- | --- |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_2)(DateTime) | Initializes a new instance of the `DailyRecurrencePattern` class that ends on the specified date. |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor)(int) | Initializes a new instance of the `DailyRecurrencePattern` class that ends after the specified number of occurrences. |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_3)(DateTime, int) | Initializes a new instance of the `DailyRecurrencePattern` class with the specified end date and interval. |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_1)(int, int) | Initializes a new instance of the `DailyRecurrencePattern` class with the specified number of occurrences and interval. |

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

## Remarks

This is the simplest pattern: [`Interval`](../recurrencepattern/interval/) says how many days lie between two occurrences, and the pattern ends either on [`EndDate`](../recurrencepattern/enddate/) or after [`Occurs`](../recurrencepattern/occurs/) occurrences.

For an event that happens only on working days, use [`WeeklyRecurrencePattern`](../weeklyrecurrencepattern/) with WeekDay instead.

## Examples

This example repeats an event every third day, five times in all.

[C#]

```csharp
appointment.Recurrence = new DailyRecurrencePattern(5, 3);

// RRULE:FREQ=DAILY;COUNT=5;INTERVAL=3;WKST=MO
Console.WriteLine(appointment.Recurrence.ToString());
```

### See Also

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


