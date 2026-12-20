---
title: "Класс TaskMsgSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.TaskMsgSaveOptions. Параметры сохранения задачи в виде сообщения Outlook MSG"
type: docs
weight: 910
url: /ru/net/aspose.email.calendar/taskmsgsaveoptions/
---
## TaskMsgSaveOptions class

Параметры сохранения задачи как сообщения Outlook (MSG).

```csharp
public sealed class TaskMsgSaveOptions : TaskSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TaskMsgSaveOptions](taskmsgsaveoptions/)() | Инициализирует новый экземпляр класса `TaskMsgSaveOptions` с настройками по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | Получает формат, в котором будет сохранена задача. |

## Замечания

Используйте этот класс при сохранении [`Task`](../task/) в файл Outlook MSG. Он наследуется от [`TaskSaveOptions`](../tasksaveoptions/) и задаёт формат MSG.

Этот формат сохраняет дополнительные свойства MAPI, специфичные для Microsoft Outlook, поэтому задача, сохранённая таким образом, открывается в Outlook с напоминанием, владельцем и информацией о прогрессе без изменений.

Класс не имеет собственных настроек, кроме унаследованного [`SaveFormat`](../tasksaveoptions/saveformat/); передайте новый экземпляр везде, где ожидается [`TaskSaveOptions`](../tasksaveoptions/).

## Примеры

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// Сохранить задачу как файл MSG
task.Save("task.msg", new TaskMsgSaveOptions());
```

### См. также

* class [TaskSaveOptions](../tasksaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


