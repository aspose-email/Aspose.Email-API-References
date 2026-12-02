---
title: Appointment.Flags
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the flags of the event such as whether it lasts all day
type: docs
weight: 110
url: /net/aspose.email.calendar/appointment/flags/
---
## Appointment.Flags property

Gets or sets the flags of the event, such as whether it lasts all day.

```csharp
public AppointmentFlags Flags { get; set; }
```

### Property Value

A combination of [`AppointmentFlags`](../../appointmentflags/) values; the default is `AppointmentFlags.None`.

## Examples

This example marks the event as an all-day one.

[C#]

```csharp
appointment.Flags = AppointmentFlags.AllDayEvent;
```

### See Also

* enum [AppointmentFlags](../../appointmentflags/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


