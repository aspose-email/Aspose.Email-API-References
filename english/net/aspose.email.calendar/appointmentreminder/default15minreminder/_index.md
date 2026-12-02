---
title: AppointmentReminder.Default15MinReminder
second_title: Aspose.Email for .NET API Reference
description: AppointmentReminder property. Gets a new reminder that shows a message 15 minutes before the event starts
type: docs
weight: 20
url: /net/aspose.email.calendar/appointmentreminder/default15minreminder/
---
## AppointmentReminder.Default15MinReminder property

Gets a new reminder that shows a message 15 minutes before the event starts.

```csharp
public static AppointmentReminder Default15MinReminder { get; }
```

### Property Value

An [`AppointmentReminder`](../) whose [`Action`](../action/) is Display and whose [`Trigger`](../trigger/) is 15 minutes before the start of the event.

## Remarks

Every call returns a new instance, so the reminder returned here can be changed without affecting any other event.

## Examples

[C#]

```csharp
appointment.Reminders.Add(AppointmentReminder.Default15MinReminder);
```

### See Also

* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


