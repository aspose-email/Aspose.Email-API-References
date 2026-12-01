---
title: Class AppointmentMsgSaveOptions
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentMsgSaveOptions class. Represents options for saving an appointment or meeting as an Outlook message MSG file
type: docs
weight: 500
url: /net/aspose.email.calendar/appointmentmsgsaveoptions/
---
## AppointmentMsgSaveOptions class

Represents options for saving an appointment or meeting as an Outlook message (MSG) file.

```csharp
public sealed class AppointmentMsgSaveOptions : AppointmentSaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [AppointmentMsgSaveOptions](appointmentmsgsaveoptions/)() | Initializes a new instance of the `AppointmentMsgSaveOptions` class with the default settings. |

## Properties

| Name | Description |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | Gets the format to which the appointment will be saved. |

## Remarks

This class is useful for converting iCalendar events to Outlook-compatible message formats while preserving important event details, such as the organizer, the attendees and their response status, the recurrence pattern and the reminders.

It has no settings of its own beyond the inherited [`SaveFormat`](../appointmentsaveoptions/saveformat/), which is always Msg. To save to iCalendar format instead, and to control how that file is written, use [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/).

## Examples

This example demonstrates how to load an event from an ICS file and save it as a .msg file using `AppointmentMsgSaveOptions`.

[C#]

```csharp
// Load the calendar event from an ICS file
var calendarEvent = Appointment.Load("event.ics");

// Save the event as a .msg file using AppointmentMsgSaveOptions
calendarEvent.Save("event.msg", new AppointmentMsgSaveOptions());
```

[Visual Basic]

```csharp
' Load the calendar event from an ICS file
Dim calendarEvent As Appointment = Appointment.Load("event.ics")

' Save the event as a .msg file using AppointmentMsgSaveOptions
calendarEvent.Save("event.msg", New AppointmentMsgSaveOptions())
```

### See Also

* class [AppointmentSaveOptions](../appointmentsaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


