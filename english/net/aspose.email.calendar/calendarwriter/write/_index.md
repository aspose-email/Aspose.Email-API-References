---
title: CalendarWriter.Write
second_title: Aspose.Email for .NET API Reference
description: CalendarWriter method. Writes an event to the calendar
type: docs
weight: 30
url: /net/aspose.email.calendar/calendarwriter/write/
---
## CalendarWriter.Write method

Writes an event to the calendar.

```csharp
public void Write(Appointment appointment)
```

| Parameter | Type | Description |
| --- | --- | --- |
| appointment | Appointment | The appointment to write. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *appointment* is `null`. |
| InvalidOperationException | The existing calendar to add the event to is not valid. |

## Remarks

The first call writes the whole calendar; every later call appends the event to it, so any number of events can be written through a single writer.

The method applies the save options to *appointment*, which changes its `Action` and, when the options specify them, its time zones. When the action is `AppointmentAction.Cancel`, the event is written as a cancellation: its status becomes CANCELLED, its summary is prefixed with "Canceled: " and its reminders are dropped.

### See Also

* class [Appointment](../../appointment/)
* class [CalendarWriter](../)
* namespace [Aspose.Email.Calendar](../../calendarwriter/)
* assembly [Aspose.Email](../../../)


