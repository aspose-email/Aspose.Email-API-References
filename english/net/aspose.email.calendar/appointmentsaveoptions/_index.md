---
title: Class AppointmentSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentSaveOptions class. The base class for appointment save options use AppointmentIcsSaveOptions or AppointmentMsgSaveOptions
type: docs
weight: 540
url: /net/aspose.email.calendar/appointmentsaveoptions/
---
## AppointmentSaveOptions class

The base class for appointment save options; use [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) or [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/).

```csharp
public abstract class AppointmentSaveOptions
```

## Properties

| Name | Description |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | Gets the format to which the appointment will be saved. |

## Remarks

This abstract class provides the base functionality for saving appointments to different formats. You should not instantiate this class directly; instead, use one of its derived classes:

* [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) for saving to iCalendar (ICS) format
* [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/) for saving to Outlook message (MSG) format

## Examples

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Use AppointmentIcsSaveOptions for ICS format
appointment.Save("appointment.ics", new AppointmentIcsSaveOptions());

// Use AppointmentMsgSaveOptions for MSG format
appointment.Save("appointment.msg", new AppointmentMsgSaveOptions());
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


