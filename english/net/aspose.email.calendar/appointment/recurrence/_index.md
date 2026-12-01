---
title: Appointment.Recurrence
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the recurrence pattern of the event or null if it does not repeat
type: docs
weight: 230
url: /net/aspose.email.calendar/appointment/recurrence/
---
## Appointment.Recurrence property

Gets or sets the recurrence pattern of the event, or `null` if it does not repeat.

```csharp
public RecurrencePattern Recurrence { get; set; }
```

### Property Value

A [`RecurrencePattern`](../../../aspose.email.calendar.recurrences/recurrencepattern/) that describes how the event repeats, or `null` for a single occurrence.

## Remarks

[`StartDate`](../startdate/) and [`EndDate`](../enddate/) define the first occurrence of the series; the pattern defines the ones that follow.

## Examples

This example makes the event repeat every week for ten weeks.

[C#]

```csharp
// Repeat once a week, ten times in all
appointment.Recurrence = new WeeklyRecurrencePattern(10, 1);
```

### See Also

* class [RecurrencePattern](../../../aspose.email.calendar.recurrences/recurrencepattern/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


