---
title: "Task.Request"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Task. Создаёт запрос задачи для отправки по электронной почте."
type: docs
weight: 200
url: /ru/net/aspose.email.calendar/task/request/
---
## Task.Request method

Создаёт запрос задачи для отправки по электронной почте.

```csharp
public AlternateView Request()
```

### Возвращаемое значение

Объект [`AlternateView`](../../../aspose.email/alternateview/) с данными iCalendar (text/calendar) для добавления в [`MailMessage`](../../../aspose.email/mailmessage/).

## Замечания

Значение METHOD равно PUBLISH, когда `Method` равно `TIPMethod.Publish`, иначе — REQUEST.

## Примеры

[C#]

```csharp
var task = new Task { Subject = "Review the API documentation" };
task.Organizer = new MailAddress("organizer@domain.com");
task.Attendees = new MailAddressCollection();
task.Attendees.Add(new MailAddress("assignee@domain.com"));

var message = new MailMessage("organizer@domain.com", "assignee@domain.com");
message.Subject = task.Subject;
message.AlternateViews.Add(task.Request());
```

### См. также

* class [AlternateView](../../../aspose.email/alternateview/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


