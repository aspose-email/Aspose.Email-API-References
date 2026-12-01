---
title: Class ReminderAttachmentCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderAttachmentCollection class. Represents a list of ReminderAttachment objects attached to a reminder
type: docs
weight: 810
url: /net/aspose.email.calendar/reminderattachmentcollection/
---
## ReminderAttachmentCollection class

Represents a list of [`ReminderAttachment`](../reminderattachment/) objects attached to a reminder.

```csharp
public class ReminderAttachmentCollection : List<ReminderAttachment>
```

## Constructors

| Name | Description |
| --- | --- |
| [ReminderAttachmentCollection](reminderattachmentcollection/)() | The default constructor. |

## Remarks

The collection holds the attachments of a single [`AppointmentReminder`](../appointmentreminder/), for example the sound file played by an audio reminder or the files sent with an email reminder.

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Audio;
reminder.Attachments.Add(new ReminderAttachment(new Uri("file:///sounds/alarm.wav")));
```

### See Also

* class [ReminderAttachment](../reminderattachment/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


