---
title: Appointment.Attendees
second_title: Aspose.Email for .NET API Reference
description: Appointment property. Gets or sets the attendees of the event except the optional ones which are in OptionalAttendees
type: docs
weight: 40
url: /net/aspose.email.calendar/appointment/attendees/
---
## Appointment.Attendees property

Gets or sets the attendees of the event, except the optional ones, which are in `OptionalAttendees`.

```csharp
public MailAddressCollection Attendees { get; set; }
```

### Property Value

A [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/) with the required participants of the event. Each of them is written as an iCalendar ATTENDEE property.

## Remarks

The attendees are the recipients of the meeting request produced by [`RequestApointment`](../requestapointment/). The optional participants are kept apart in [`OptionalAttendees`](../optionalattendees/).

### See Also

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


