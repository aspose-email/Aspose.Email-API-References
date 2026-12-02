---
title: Enum AppointmentSaveFormat
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentSaveFormat enum. Specifies the formats in which an appointment can be saved
type: docs
weight: 530
url: /net/aspose.email.calendar/appointmentsaveformat/
---
## AppointmentSaveFormat enumeration

Specifies the formats in which an appointment can be saved.

```csharp
public enum AppointmentSaveFormat
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Ics | `0` | iCalendar (ICS) format. A standard calendar format compatible with most calendar applications. |
| Msg | `1` | Outlook message (MSG) format. A Microsoft Outlook-specific format that preserves additional MAPI properties. |

## Remarks

These values determine the output format when saving an [`Appointment`](../appointment/) to a file or stream. Use with the [`Save`](../appointment/save/) method by specifying the appropriate save options ([`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) for ICS or [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/) for MSG).

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Save as ICS file
appointment.Save("appointment.ics", new AppointmentIcsSaveOptions());

// Save as MSG file
appointment.Save("appointment.msg", new AppointmentMsgSaveOptions());
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


