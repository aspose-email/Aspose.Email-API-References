---
title: Enum MSIntendedStatus
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.MSIntendedStatus enum. Defines how the organizer wants attendees to show the time of a meeting as used by Microsoft Outlook and Exchange the XMICROSOFTCDOINTENDEDSTATUS property
type: docs
weight: 610
url: /net/aspose.email.calendar/msintendedstatus/
---
## MSIntendedStatus enumeration

Defines how the organizer wants attendees to show the time of a meeting, as used by Microsoft Outlook and Exchange (the X-MICROSOFT-CDO-INTENDEDSTATUS property).

```csharp
public enum MSIntendedStatus
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NotDefined | `-1` | The status is not set. The calendar application will use the attendee's default behavior. |
| Free | `0` | The time is shown as free. The period is available and not scheduled. |
| Tentative | `1` | The time is shown as tentative. The period has a tentative commitment that may change. |
| Busy | `2` | The time is shown as busy. The period has a confirmed appointment or meeting. |
| Oof | `3` | The time is shown as out of office. The period represents out-of-office status (OOF). |
| WorkingElsewhere | `4` | The time is shown as working elsewhere. The period represents remote work or work at a different location. |

## Remarks

This property indicates the organizer's intention for how the meeting time should appear in attendees' calendars. It allows the organizer to suggest how attendees should mark their availability for the meeting.

For example, an organizer may set this to Busy to suggest that attendees block their calendars, even if the attendee's default is to show tentative events as tentative.

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftIntendedStatus = MSIntendedStatus.Busy;
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


