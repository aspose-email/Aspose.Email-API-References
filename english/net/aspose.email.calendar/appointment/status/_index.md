---
title: Appointment.Status
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the status of the event such as tentative or confirmed the iCalendar STATUS property. The default for a new appointment is AppointmentStatus.Tentative
type: docs
weight: 280
url: /net/aspose.email.calendar/appointment/status/
---
## Appointment.Status property

Gets or sets the status of the event, such as tentative or confirmed (the iCalendar STATUS property). The default for a new appointment is `AppointmentStatus.Tentative`.

```csharp
public AppointmentStatus Status { get; set; }
```

### Property Value

An [`AppointmentStatus`](../../appointmentstatus/) value describing the state of the event itself.

## Remarks

[`CancelAppointment`](../cancelappointment/) sets the status to `AppointmentStatus.Cancelled` in the cancellation it produces, so there is no need to set it by hand when calling off a meeting.

### See Also

* enum [AppointmentStatus](../../appointmentstatus/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


