---
title: Appointment.Transparency
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets whether the event blocks time in free/busy searches the iCalendar TRANSP property. The default for a new appointment is AppointmentTransparency.Opaque
type: docs
weight: 300
url: /net/aspose.email.calendar/appointment/transparency/
---
## Appointment.Transparency property

Gets or sets whether the event blocks time in free/busy searches (the iCalendar TRANSP property). The default for a new appointment is `AppointmentTransparency.Opaque`.

```csharp
public AppointmentTransparency Transparency { get; set; }
```

### Property Value

`AppointmentTransparency.Opaque` to take up the time, or `AppointmentTransparency.Transparent` to leave it available.

## Remarks

This is the standard iCalendar way of showing availability. Microsoft Outlook and Exchange use [`MicrosoftBusyStatus`](../microsoftbusystatus/) instead, which distinguishes further states such as tentative and out of office.

### See Also

* enum [AppointmentTransparency](../../appointmenttransparency/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


