---
title: "Task.Attendees"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Task. Получает или задает назначенных участников задачи."
type: docs
weight: 40
url: /ru/net/aspose.email.calendar/task/attendees/
---
## Task.Attendees property

Получает или задаёт участников (исполнителей) задачи.

```csharp
public MailAddressCollection Attendees { get; set; }
```

### Property Value

Коллекция [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/) с пользователями, которым назначена задача.

## Замечания

Каждый участник записывается как свойство iCalendar ATTENDEE. Задача, назначенная кому‑то, также должна иметь [`Organizer`](../organizer/) и [`Method`](../method/) со значением `TIPMethod.Request`.

### См. также

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


