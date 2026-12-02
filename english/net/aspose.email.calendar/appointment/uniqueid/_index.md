---
title: Appointment.UniqueId
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the unique identifier of the event the iCalendar UID property. In Microsoft Exchange it corresponds to the PidLidGlobalObjectId MAPI property
type: docs
weight: 310
url: /net/aspose.email.calendar/appointment/uniqueid/
---
## Appointment.UniqueId property

Gets or sets the unique identifier of the event (the iCalendar UID property). In Microsoft Exchange it corresponds to the PidLidGlobalObjectId MAPI property.

```csharp
public string UniqueId { get; set; }
```

### Property Value

A globally unique identifier of the event.

## Remarks

All copies of the same event share this identifier, which is how an update or a cancellation is matched to the event it refers to. Keep it unchanged when resending an event, and give a new event an identifier of its own.

### See Also

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


