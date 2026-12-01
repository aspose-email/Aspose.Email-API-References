---
title: AppointmentReminder.Duration
second_title: Aspose.Email for .NET API Reference
description: AppointmentReminder property. Gets or sets the interval between repetitions of the reminder. Use it together with Repeat
type: docs
weight: 70
url: /net/aspose.email.calendar/appointmentreminder/duration/
---
## AppointmentReminder.Duration property

Gets or sets the interval between repetitions of the reminder. Use it together with `Repeat`.

```csharp
public ReminderDuration Duration { get; set; }
```

### Property Value

A [`ReminderDuration`](../../reminderduration/) with the delay between two repetitions, or `null` when the reminder does not repeat.

## Remarks

The duration is written only when [`Repeat`](../repeat/) is greater than zero, since a repetition interval has no meaning on its own.

### See Also

* class [ReminderDuration](../../reminderduration/)
* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


