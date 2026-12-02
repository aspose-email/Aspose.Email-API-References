---
title: Enum AppointmentTransparency
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentTransparency enum. Defines whether an event blocks time in free/busy searches the iCalendar TRANSP property
type: docs
weight: 560
url: /net/aspose.email.calendar/appointmenttransparency/
---
## AppointmentTransparency enumeration

Defines whether an event blocks time in free/busy searches (the iCalendar TRANSP property).

```csharp
public enum AppointmentTransparency
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NotDefined | `-1` | Transparency is not set. The calendar application will use its default behavior. |
| Transparent | `0` | The event does not block time and is shown as free. The period is available for scheduling. |
| Opaque | `2` | The event blocks time and is shown as busy. The period is not available for scheduling. |

## Remarks

These values control how an event appears in free/busy searches and calendar availability calculations. Use the [`Transparency`](../appointment/transparency/) property to set the transparency of your appointments.

The TRANSP property is part of the iCalendar standard (RFC 5545) and affects how other users' calendar applications display your availability.

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Transparency = AppointmentTransparency.Opaque;
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


