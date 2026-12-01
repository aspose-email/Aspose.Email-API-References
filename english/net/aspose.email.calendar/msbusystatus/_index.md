---
title: Enum MSBusyStatus
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.MSBusyStatus enum. Defines how the time of an event is shown in a calendar as used by Microsoft Outlook and Exchange the XMICROSOFTCDOBUSYSTATUS property
type: docs
weight: 590
url: /net/aspose.email.calendar/msbusystatus/
---
## MSBusyStatus enumeration

Defines how the time of an event is shown in a calendar, as used by Microsoft Outlook and Exchange (the X-MICROSOFT-CDO-BUSYSTATUS property).

```csharp
public enum MSBusyStatus
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NotDefined | `-1` | The status is not set. The X-MICROSOFT-CDO-BUSYSTATUS property is not written. |
| Free | `0` | The time is shown as free. The period stays available for other meetings. |
| Tentative | `1` | The time is shown as tentative. The period has a provisional commitment that may still change. |
| Busy | `2` | The time is shown as busy. The period is taken and other meetings should not be scheduled in it. |
| Oof | `3` | The time is shown as out of office. The user is away and unavailable for the period. |
| WorkingElsewhere | `4` | The time is shown as working elsewhere. The user is working, but not at the usual location. |

## Remarks

This value controls the availability that other users see for the period of the event when they look at free/busy information, for example while scheduling a meeting.

It describes how the owner of the calendar shows the time. To suggest how attendees should show the time of a meeting, the organizer uses [`MSIntendedStatus`](../msintendedstatus/) instead. To describe the state of the event itself, use [`AppointmentStatus`](../appointmentstatus/).

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftBusyStatus = MSBusyStatus.Busy;
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


