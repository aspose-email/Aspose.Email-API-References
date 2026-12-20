---
title: "Appointment.Attendees"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Appointment. Получает или задает участников события, за исключением необязательных, которые находятся в OptionalAttendees."
type: docs
weight: 40
url: /ru/net/aspose.email.calendar/appointment/attendees/
---
## Appointment.Attendees property

Получает или задаёт участников события, за исключением необязательных, которые находятся в `OptionalAttendees`.

```csharp
public MailAddressCollection Attendees { get; set; }
```

### Property Value

Коллекция [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/) с обязательными участниками события. Каждый из них записывается как свойство iCalendar ATTENDEE.

## Замечания

Участники являются получателями запроса на встречу, созданного с помощью [`RequestApointment`](../requestapointment/). Необязательные участники хранятся отдельно в [`OptionalAttendees`](../optionalattendees/).

### См. также

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


