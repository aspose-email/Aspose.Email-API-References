---
title: "Перечисление TaskStatus"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.TaskStatus. Определяет степень выполнения работы над задачей"
type: docs
weight: 930
url: /ru/net/aspose.email.calendar/taskstatus/
---
## TaskStatus enumeration

Определяет степень выполнения работы над задачей.

```csharp
public enum TaskStatus
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| NotStarted | `0` | Работа над задачей не началась. Задача находится в ожидании или запланирована на будущее. |
| InProgress | `1` | Работа над задачей в процессе. Задача активно выполняется. |
| Complete | `2` | Задача завершена. Вся необходимая работа выполнена. |
| Waiting | `3` | Задача ожидает кого‑то другого. Она не может продолжаться, пока внешние зависимости не будут решены. |
| Deferred | `4` | Работа над задачей отложена. Задача перенесена или задержана на неопределённый срок. |

## Замечания

Эти значения отслеживают состояние завершения задачи на протяжении её жизненного цикла. Используйте свойство [`Status`](../task/status/), чтобы установить или проверить текущий статус задачи.

Типичная последовательность выполнения задачи: NotStarted → InProgress → Complete, хотя задачи также могут быть установлены в состояния Waiting или Deferred по необходимости.

## Примеры

[C#]

```csharp
var task = new Task();
task.Subject = "Review project proposal";
task.Status = TaskStatus.InProgress;
task.PercentComplete = 50.0f;
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


