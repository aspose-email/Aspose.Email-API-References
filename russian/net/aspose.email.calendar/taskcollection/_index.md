---
title: "Класс TaskCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.TaskCollection. Коллекция объектов Task, которую можно обрабатывать как единое целое"
type: docs
weight: 890
url: /ru/net/aspose.email.calendar/taskcollection/
---
## TaskCollection class

Коллекция объектов [`Task`](../task/), которую можно обрабатывать как единое целое.

```csharp
public class TaskCollection : Collection<Task>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TaskCollection](taskcollection/)() | Конструктор по умолчанию. |

## Замечания

Этот класс коллекции предоставляет строго типизированный список задач, который можно использовать для совместного управления несколькими объектами задач. Он поддерживает стандартные операции коллекции, такие как добавление, удаление и перебор задач.

Используйте эту коллекцию при работе с несколькими задачами или при привязке данных задач к элементам управления UI.

## Примеры

[C#]

```csharp
var collection = new TaskCollection();

// Добавьте задачи в коллекцию
var task1 = new Task();
task1.Subject = "Task 1";
collection.Add(task1);

var task2 = new Task();
task2.Subject = "Task 2";
collection.Add(task2);

// Перебирайте задачи
foreach (var task in collection)
{
    Console.WriteLine(task.Subject);
}
```

### См. также

* class [Task](../task/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


