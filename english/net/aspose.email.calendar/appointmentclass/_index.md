---
title: Enum AppointmentClass
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.AppointmentClass enum. Defines the access classification of an event the iCalendar CLASS property
type: docs
weight: 430
url: /net/aspose.email.calendar/appointmentclass/
---
## AppointmentClass enumeration

Defines the access classification of an event (the iCalendar CLASS property).

```csharp
public enum AppointmentClass
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NotDefined | `-1` | The classification is not set. The calendar application may use its default behavior. |
| Public | `0` | Public access. The event is publicly visible to all users with calendar access. |
| Private | `1` | Private access. The event is private and may be restricted to specific users. |
| Confidential | `2` | Confidential access. The event is confidential and access may be heavily restricted. |

## Remarks

These values specify who can view or access an event in a calendar. Use the [`Class`](../appointment/class/) property to set the classification of your appointments.

The CLASS property is part of the iCalendar standard (RFC 5545) and is used by calendar applications to determine access control for events.

## Examples

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Class = AppointmentClass.Private;
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


