---
title: AppointmentReminder.Action
second_title: Aspose.Email for .NET API Reference
description: AppointmentReminder property. Gets or sets what happens when the reminder triggers such as showing a message or sending an email
type: docs
weight: 30
url: /net/aspose.email.calendar/appointmentreminder/action/
---
## AppointmentReminder.Action property

Gets or sets what happens when the reminder triggers, such as showing a message or sending an email.

```csharp
public ReminderAction Action { get; set; }
```

### Property Value

A [`ReminderAction`](../../reminderaction/) value; the default is None.

## Remarks

The action decides which of the other properties are used: Display needs [`Description`](../description/), Email needs [`Summary`](../summary/), [`Description`](../description/) and [`Attendees`](../attendees/), and Audio may use a sound file from [`Attachments`](../attachments/).

### See Also

* enum [ReminderAction](../../reminderaction/)
* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


