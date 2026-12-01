---
title: Class ReminderAttendee
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderAttendee class. Represents a recipient of an email reminder
type: docs
weight: 820
url: /net/aspose.email.calendar/reminderattendee/
---
## ReminderAttendee class

Represents a recipient of an email reminder.

```csharp
public class ReminderAttendee
```

## Constructors

| Name | Description |
| --- | --- |
| [ReminderAttendee](reminderattendee/)(string) | Initializes a new instance of the `ReminderAttendee` class. |

## Properties

| Name | Description |
| --- | --- |
| [Address](../../aspose.email.calendar/reminderattendee/address/) { get; set; } | Gets or sets the email address of the recipient. |

## Remarks

Use this class to specify email recipients for email-type reminders (Email). Each reminder can have multiple attendees specified in the [`Attendees`](../appointmentreminder/attendees/) collection.

The email address provided is validated when the object is created to ensure it's a valid SMTP address.

## Examples

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Description = "Meeting starting soon";

// Add recipients
reminder.Attendees.Add(new ReminderAttendee("attendee1@domain.com"));
reminder.Attendees.Add(new ReminderAttendee("attendee2@domain.com"));

// Add to appointment
appointment.Reminders.Add(reminder);
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


