---
title: Class ReminderAttendeeCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderAttendeeCollection class. Represents a list of ReminderAttendee objects notified by a reminder
type: docs
weight: 830
url: /net/aspose.email.calendar/reminderattendeecollection/
---
## ReminderAttendeeCollection class

Represents a list of [`ReminderAttendee`](../reminderattendee/) objects notified by a reminder.

```csharp
public class ReminderAttendeeCollection : List<ReminderAttendee>
```

## Constructors

| Name | Description |
| --- | --- |
| [ReminderAttendeeCollection](reminderattendeecollection/)() | The default constructor. |

## Remarks

The collection holds the recipients of a single [`AppointmentReminder`](../appointmentreminder/). It is used by email reminders, where every attendee in the list receives the reminder message.

It derives from List, so all list operations such as `Add`, `Remove`, `Count` and indexing are available.

## Examples

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));
```

### See Also

* class [ReminderAttendee](../reminderattendee/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


