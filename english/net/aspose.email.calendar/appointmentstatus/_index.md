---
title: Enum AppointmentStatus
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentStatus enum. Defines the overall confirmation status of an event the iCalendar STATUS property
type: docs
weight: 550
url: /net/aspose.email.calendar/appointmentstatus/
---
## AppointmentStatus enumeration

Defines the overall confirmation status of an event (the iCalendar STATUS property).

```csharp
public enum AppointmentStatus
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NotDefined | `-1` | The status is not set. The STATUS property is not written to the iCalendar file. |
| Cancelled | `0` | The event is cancelled. It is kept in the calendar so that attendees are notified that it will not take place. |
| Tentative | `1` | The event is tentative. The organizer has not confirmed it yet, so it may still be changed or cancelled. |
| Confirmed | `2` | The event is confirmed. The organizer has committed to it and it is expected to take place as scheduled. |

## Remarks

The status describes whether the event has been confirmed by the organizer, is still tentative, or has been called off. It is stored in the STATUS property of the VEVENT component, as defined in RFC 5545.

Unlike [`MSBusyStatus`](../msbusystatus/), which controls how the time is displayed in a calendar, this value describes the state of the event itself.

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Status = AppointmentStatus.Confirmed;
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


