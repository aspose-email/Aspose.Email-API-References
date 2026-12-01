---
title: Appointment.OptionalAttendees
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets the optional attendees of the event those with ROLEOPTPARTICIPANT
type: docs
weight: 200
url: /net/aspose.email.calendar/appointment/optionalattendees/
---
## Appointment.OptionalAttendees property

Gets the optional attendees of the event (those with ROLE=OPT-PARTICIPANT).

```csharp
public MailAddressCollection OptionalAttendees { get; }
```

### Property Value

A [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/) with the participants whose presence is welcome but not required.

## Remarks

The collection is read-only as a property but its contents can be changed, so optional attendees are added to the collection returned here rather than by assigning a new one.

### See Also

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


