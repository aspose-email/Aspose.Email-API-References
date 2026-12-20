---
title: "Класс MapiCalendarAttendees"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarAttendees. Участники встречи и настройки их ответов."
type: docs
weight: 16830
url: /ru/net/aspose.email.mapi/mapicalendarattendees/
---
## MapiCalendarAttendees class

Участники совещания и настройки их ответов.

```csharp
public sealed class MapiCalendarAttendees
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendarAttendees](mapicalendarattendees/)() | Инициализирует новый экземпляр класса `MapiCalendarAttendees`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AppointmentRecipients](../../aspose.email.mapi/mapicalendarattendees/appointmentrecipients/) { get; set; } | Получает или задает участников, которым отправлена встреча. |
| [AppointmentUnsendableRecipients](../../aspose.email.mapi/mapicalendarattendees/appointmentunsendablerecipients/) { get; set; } | Получает или задает участников, которым нельзя отправить встречу, например, участников, удалённых из неё. |
| [NotAllowPropose](../../aspose.email.mapi/mapicalendarattendees/notallowpropose/) { get; set; } | Получает или задает значение, указывающее, запрещено ли участникам предлагать новое время встречи. |
| [ResponseRequested](../../aspose.email.mapi/mapicalendarattendees/responserequested/) { get; set; } | Получает или задает значение, указывающее, запрашивает ли организатор ответы от участников. |

## Замечания

Возвращается через [`Attendees`](../mapicalendar/attendees/). [`AppointmentRecipients`](./appointmentrecipients/) содержит участников, которым отправляется встреча; [`AppointmentUnsendableRecipients`](./appointmentunsendablerecipients/) содержит участников, которым нельзя отправить, например удалённых участников. [`NotAllowPropose`](./notallowpropose/) и [`ResponseRequested`](./responserequested/) управляют тем, как участники могут отвечать.

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


