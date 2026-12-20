---
title: "Перечисление ReminderRelated"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.ReminderRelated. Определяет, измеряется ли относительный триггер напоминания от начала или от конца события"
type: docs
weight: 850
url: /ru/net/aspose.email.calendar/reminderrelated/
---
## ReminderRelated enumeration

Определяет, измеряется ли относительный триггер напоминания от начала или от конца события.

```csharp
public enum ReminderRelated
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Start | `0` | Триггер относится к началу события. Используйте отрицательные длительности, чтобы сработать до события. |
| End | `1` | Триггер относится к концу события. Используйте положительные длительности, чтобы сработать после события. |

## Замечания

Используйте это перечисление с [`ReminderTrigger`](../remindertrigger/), чтобы указать, должно ли напоминание срабатывать относительно начала или конца события.

Например, чтобы напомнить за 15 минут до начала встречи, используйте Start с отрицательной длительностью. Чтобы напомнить за 10 минут после окончания встречи, используйте End с положительной длительностью.

## Примеры

[C#]

```csharp
// Сработать за 15 минут до начала встречи
var trigger = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, -15, 0)), ReminderRelated.Start);

// Сработать за 10 минут после окончания встречи
var trigger = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, 10, 0)), ReminderRelated.End);
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


