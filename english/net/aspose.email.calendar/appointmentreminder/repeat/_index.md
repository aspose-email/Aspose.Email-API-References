---
title: AppointmentReminder.Repeat
second_title: Aspose.Email for .NET API Reference
description: AppointmentReminder property. Gets or sets how many more times the reminder repeats after it first triggers. Use it together with Duration
type: docs
weight: 80
url: /net/aspose.email.calendar/appointmentreminder/repeat/
---
## AppointmentReminder.Repeat property

Gets or sets how many more times the reminder repeats after it first triggers. Use it together with `Duration`.

```csharp
public int Repeat { get; set; }
```

### Property Value

The number of additional times the reminder triggers; the default is 0.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | The value assigned is negative. |

## Examples

This example repeats the reminder three more times, five minutes apart.

[C#]

```csharp
reminder.Repeat = 3;
reminder.Duration = new ReminderDuration(new TimeSpan(0, 5, 0));
```

### See Also

* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


