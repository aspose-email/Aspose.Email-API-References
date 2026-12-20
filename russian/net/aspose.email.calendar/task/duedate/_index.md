---
title: "Task.DueDate"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство Task. Получает или задает дату, к которой пользователь ожидает завершения работы над задачей."
type: docs
weight: 60
url: /ru/net/aspose.email.calendar/task/duedate/
---
## Task.DueDate property

Получает или задаёт дату, к которой пользователь ожидает завершения работы над задачей.

```csharp
public DateTime DueDate { get; set; }
```

### Property Value

Крайний срок задачи, записывается в свойство iCalendar DUE.

## Замечания

Дата завершения не должна быть раньше, чем [`StartDate`](../startdate/). Календарные приложения обычно отображают задачу как просроченную, когда эта дата прошла и [`Status`](../status/) не равен `TaskStatus.Complete`.

### См. также

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


