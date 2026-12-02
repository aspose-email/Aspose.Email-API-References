---
title: Appointment.Reminders
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets the reminders alarms of the event
type: docs
weight: 240
url: /net/aspose.email.calendar/appointment/reminders/
---
## Appointment.Reminders property

Gets the reminders (alarms) of the event.

```csharp
public AppointmentReminderCollection Reminders { get; }
```

### Property Value

An [`AppointmentReminderCollection`](../../appointmentremindercollection/) with the alarms of the event, which is empty for a new appointment.

## Remarks

The collection is read-only as a property but its contents can be changed. An event may carry several reminders, each with its own action and trigger.

## Examples

[C#]

```csharp
appointment.Reminders.Add(AppointmentReminder.Default15MinReminder);
```

### See Also

* class [AppointmentReminderCollection](../../appointmentremindercollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


