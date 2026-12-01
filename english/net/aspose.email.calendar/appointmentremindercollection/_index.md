---
title: Class AppointmentReminderCollection
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentReminderCollection class. A collection of AppointmentReminder objects that represent the reminders for an appointment
type: docs
weight: 520
url: /net/aspose.email.calendar/appointmentremindercollection/
---
## AppointmentReminderCollection class

A collection of [`AppointmentReminder`](../appointmentreminder/) objects that represent the reminders for an appointment.

```csharp
public class AppointmentReminderCollection : List<AppointmentReminder>
```

## Constructors

| Name | Description |
| --- | --- |
| [AppointmentReminderCollection](appointmentremindercollection/)() | The default constructor. |

## Remarks

This collection class provides a strongly-typed list of reminders that can be used to manage multiple reminder objects for an appointment. It supports standard collection operations such as adding, removing, and iterating through reminders.

Use the [`Reminders`](../appointment/reminders/) property to access the reminders collection of an appointment.

## Examples

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// Add a reminder to the appointment
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Display;
reminder.Description = "Meeting starting in 15 minutes";
appointment.Reminders.Add(reminder);

// Iterate through reminders
foreach (var rem in appointment.Reminders)
{
    Console.WriteLine(rem.Description);
}
```

### See Also

* class [AppointmentReminder](../appointmentreminder/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


