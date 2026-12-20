---
title: "Класс ReminderDuration"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.ReminderDuration. Представляет длительность времени, используемую триггером напоминания или в качестве интервала повторения"
type: docs
weight: 840
url: /ru/net/aspose.email.calendar/reminderduration/
---
## ReminderDuration class

Представляет длительность времени, используемую триггером напоминания или в качестве интервала повторения.

```csharp
public class ReminderDuration
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReminderDuration](reminderduration/)(TimeSpan) | Инициализирует новый экземпляр класса `ReminderDuration`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Duration](../../aspose.email.calendar/reminderduration/duration/) { get; } | Получает длительность времени. Отрицательное значение означает время до начала или окончания события. |

## Замечания

Этот класс инкапсулирует длительность времени, которая может быть положительной или отрицательной. Он в основном используется с [`ReminderTrigger`](../remindertrigger/) для указания, когда напоминание должно сработать относительно события.

Используйте отрицательные длительности, чтобы сработать до события (например, за 15 минут до начала), и положительные длительности, чтобы сработать после события (например, за 10 минут после окончания).

## Примеры

[C#]

```csharp
// За 15 минут до начала события
var beforeTrigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(0, -15, 0)), 
    ReminderRelated.Start);

// За 5 минут после окончания события
var afterTrigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(0, 5, 0)), 
    ReminderRelated.End);
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


