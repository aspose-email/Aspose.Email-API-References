---
title: "Класс ReminderTrigger"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.ReminderTrigger. Определяет, когда напоминание срабатывает в абсолютную дату и время или во времени, относительном к началу или концу события"
type: docs
weight: 860
url: /ru/net/aspose.email.calendar/remindertrigger/
---
## ReminderTrigger class

Определяет, когда срабатывает напоминание: в конкретную дату и время или в момент, относительный к началу или окончанию события.

```csharp
public class ReminderTrigger
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReminderTrigger](remindertrigger/#constructor_1)(DateTime) | Инициализирует новый экземпляр класса `ReminderTrigger`, который срабатывает в абсолютную дату и время. |
| [ReminderTrigger](remindertrigger/#constructor)(ReminderDuration, ReminderRelated) | Инициализирует новый экземпляр класса `ReminderTrigger`, который срабатывает во времени, относительном к событию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [DateTime](../../aspose.email.calendar/remindertrigger/datetime/) { get; set; } | Получает или задает абсолютную дату и время срабатывания. Установка значения очищает [`Duration`](./duration/); `DateTime.MinValue` означает, что значение не установлено. |
| [Duration](../../aspose.email.calendar/remindertrigger/duration/) { get; set; } | Получает или задает время срабатывания относительно начала или конца события. Установка значения очищает [`DateTime`](./datetime/). |
| [Related](../../aspose.email.calendar/remindertrigger/related/) { get; set; } | Получает или задает, измеряется ли [`Duration`](./duration/) от начала или от конца события. Не используется с абсолютным [`DateTime`](./datetime/). |

## Замечания

Этот класс позволяет задавать триггеры напоминаний двумя способами:

* [`DateTime`](./datetime/) - Triggers at an absolute point in time
* [`Duration`](./duration/) with [`Related`](./related/) - Triggers relative to the event's start or end time

Используйте отрицательные длительности с Start, чтобы сработать до события, или положительные длительности с End, чтобы сработать после события.

## Примеры

[C#]

```csharp
// Сработать за 15 минут до начала события
var trigger1 = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, -15, 0)), ReminderRelated.Start);

// Сработать за 10 минут после окончания события
var trigger2 = new ReminderTrigger(new ReminderDuration(new TimeSpan(0, 10, 0)), ReminderRelated.End);

// Сработать в конкретную дату и время
var trigger3 = new ReminderTrigger(new DateTime(2026, 10, 31, 13, 45, 0));
```

### См. также

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


