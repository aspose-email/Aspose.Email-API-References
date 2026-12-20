---
title: "Класс TaskIcsSaveOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.TaskIcsSaveOptions. Параметры для сохранения задачи в формате iCalendar ICS"
type: docs
weight: 900
url: /ru/net/aspose.email.calendar/taskicssaveoptions/
---
## TaskIcsSaveOptions class

Параметры сохранения задачи в формате iCalendar (ICS).

```csharp
public sealed class TaskIcsSaveOptions : TaskSaveOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TaskIcsSaveOptions](taskicssaveoptions/)() | Инициализирует новый экземпляр класса `TaskIcsSaveOptions` с настройками по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/tasksaveoptions/saveformat/) { get; } | Получает формат, в котором будет сохранена задача. |

## Замечания

Используйте этот класс при сохранении [`Task`](../task/) в файл iCalendar. Он наследуется от [`TaskSaveOptions`](../tasksaveoptions/) и задаёт формат ICS.

Формат ICS сохраняет задачу как компонент VTODO, поэтому такие свойства, как тема, даты начала и завершения, статус и процент выполнения, сохраняются в виде, который может прочитать любое приложение, поддерживающее iCalendar.

Класс не имеет собственных настроек, кроме унаследованного [`SaveFormat`](../tasksaveoptions/saveformat/); передайте новый экземпляр везде, где ожидается [`TaskSaveOptions`](../tasksaveoptions/).

## Примеры

[C#]

```csharp
var task = new Task();
task.Subject = "Review documentation";

// Сохранить задачу как файл ICS
task.Save("task.ics", new TaskIcsSaveOptions());
```

### См. также

* class [TaskSaveOptions](../tasksaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


