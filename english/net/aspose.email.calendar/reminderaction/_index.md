---
title: Enum ReminderAction
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderAction enum. Defines what happens when a reminder triggers the iCalendar ACTION property
type: docs
weight: 790
url: /net/aspose.email.calendar/reminderaction/
---
## ReminderAction enumeration

Defines what happens when a reminder triggers (the iCalendar ACTION property).

```csharp
public enum ReminderAction
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Audio | `0` | Plays a sound. Use with [`Attachments`](../appointmentreminder/attachments/) to specify the sound file. |
| Display | `1` | Shows a message dialog. The message text is specified in [`Description`](../appointmentreminder/description/). |
| Email | `2` | Sends an email notification. Use [`Attendees`](../appointmentreminder/attendees/) to specify recipients and [`Description`](../appointmentreminder/description/) for the message body. |
| Procedure | `3` | Runs a procedure or script. Not commonly supported by all calendar applications. |
| None | `4` | Does nothing. No notification occurs when the reminder triggers. |

## Remarks

These values determine the type of notification that occurs when a reminder triggers. Each action type supports different properties - for example, Email actions support [`Attendees`](../appointmentreminder/attendees/) and [`Attachments`](../appointmentreminder/attachments/), while Audio actions support [`Attachments`](../appointmentreminder/attachments/) for the sound file.

Use the [`Action`](../appointmentreminder/action/) property to set how you want reminders to notify you.

## Examples

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Description = "Meeting starting soon";
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


