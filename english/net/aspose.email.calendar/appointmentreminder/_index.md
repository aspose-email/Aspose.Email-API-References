---
title: Class AppointmentReminder
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentReminder class. Represents a reminder of an event the iCalendar VALARM component
type: docs
weight: 510
url: /net/aspose.email.calendar/appointmentreminder/
---
## AppointmentReminder class

Represents a reminder of an event (the iCalendar VALARM component).

```csharp
public class AppointmentReminder
```

## Constructors

| Name | Description |
| --- | --- |
| [AppointmentReminder](appointmentreminder/)() | Initializes a new instance of the `AppointmentReminder` class with empty attendee and attachment collections. |

## Properties

| Name | Description |
| --- | --- |
| static [Default15MinReminder](../../aspose.email.calendar/appointmentreminder/default15minreminder/) { get; } | Gets a new reminder that shows a message 15 minutes before the event starts. |
| [Action](../../aspose.email.calendar/appointmentreminder/action/) { get; set; } | Gets or sets what happens when the reminder triggers, such as showing a message or sending an email. |
| [Attachments](../../aspose.email.calendar/appointmentreminder/attachments/) { get; } | Gets the files attached to the reminder, such as the sound of an audio reminder. |
| [Attendees](../../aspose.email.calendar/appointmentreminder/attendees/) { get; } | Gets the recipients of an email reminder. |
| [Description](../../aspose.email.calendar/appointmentreminder/description/) { get; set; } | Gets or sets the text of the reminder: the message to show, or the body of an email reminder. |
| [Duration](../../aspose.email.calendar/appointmentreminder/duration/) { get; set; } | Gets or sets the interval between repetitions of the reminder. Use it together with `Repeat`. |
| [Repeat](../../aspose.email.calendar/appointmentreminder/repeat/) { get; set; } | Gets or sets how many more times the reminder repeats after it first triggers. Use it together with `Duration`. |
| [Summary](../../aspose.email.calendar/appointmentreminder/summary/) { get; set; } | Gets or sets a short summary of the reminder, used as the subject of an email reminder. |
| [Trigger](../../aspose.email.calendar/appointmentreminder/trigger/) { get; set; } | Gets or sets when the reminder triggers. |

## Remarks

A reminder tells a calendar application to do something at a given moment before or after an event, such as display a message, play a sound or send an email. Add reminders to [`Reminders`](../appointment/reminders/); an event may carry several of them.

Two properties define a reminder: [`Action`](./action/), which says what happens, and [`Trigger`](./trigger/), which says when it happens. Set [`Duration`](./duration/) and [`Repeat`](./repeat/) together to make the reminder fire more than once.

Use [`Default15MinReminder`](./default15minreminder/) for the common case of a message shown a quarter of an hour before the start of the event.

## Examples

This example adds a reminder that sends an email one hour before the event starts.

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Summary = "Monthly meeting";
reminder.Description = "The monthly meeting starts in one hour.";
reminder.Trigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(-1, 0, 0)),
    ReminderRelated.Start);
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));

appointment.Reminders.Add(reminder);
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


