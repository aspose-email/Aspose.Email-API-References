---
title: "Класс TaskSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.TaskSaveOptions. Базовый класс для параметров сохранения задач, используйте TaskIcsSaveOptions или TaskMsgSaveOptions"
type: docs
weight: 920
url: /ru/net/aspose.email.calendar/tasksaveoptions/
---
## TaskSaveOptions class

Базовый класс для параметров сохранения задач; используйте [`TaskIcsSaveOptions`](../taskicssaveoptions/) или [`TaskMsgSaveOptions`](../taskmsgsaveoptions/).

```csharp
public abstract class TaskSaveOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | Получает формат, в котором будет сохранена задача. |

## Замечания

Этот абстрактный класс только определяет формат, в который сохраняется [`Task`](../task/). Не создавайте его напрямую; вместо этого используйте один из производных классов:

* [`TaskIcsSaveOptions`](../taskicssaveoptions/) for saving to iCalendar (ICS) format.
* [`TaskMsgSaveOptions`](../taskmsgsaveoptions/) for saving to Outlook message (MSG) format.

Экземпляр любого из этих классов принимается методами [`Save`](../task/save/) и [`Save`](../task/save/).

## Примеры

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// Используйте TaskIcsSaveOptions для формата ICS
task.Save("task.ics", new TaskIcsSaveOptions());

// Используйте TaskMsgSaveOptions для формата MSG
task.Save("task.msg", new TaskMsgSaveOptions());
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


