---
title: "Класс DailyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.DailyRecurrencePattern class. Представляет шаблон повторения ежедневного типа, событие которое повторяется каждый день или каждые несколько дней."
type: docs
weight: 680
url: /ru/net/aspose.email.calendar.recurrences/dailyrecurrencepattern/
---
## DailyRecurrencePattern class

Представляет шаблон повторения ежедневного типа: событие, которое повторяется каждый день или каждые несколько дней.

```csharp
public class DailyRecurrencePattern : RecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_2)(DateTime) | Инициализирует новый экземпляр класса `DailyRecurrencePattern`, который заканчивается в указанную дату. |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor)(int) | Инициализирует новый экземпляр класса `DailyRecurrencePattern`, который заканчивается после указанного количества повторений. |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_3)(DateTime, int) | Инициализирует новый экземпляр класса `DailyRecurrencePattern` с указанной датой окончания и интервалом. |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_1)(int, int) | Инициализирует новый экземпляр класса `DailyRecurrencePattern` с указанным количеством повторений и интервалом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Получает или задаёт дату, на которую заканчивается повторение. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Получает или задаёт количество единиц повторения между двумя вхождениями. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Получает или задаёт количество повторений, после которых повторение заканчивается. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Получает или задаёт день, с которого начинается неделя. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Возвращает строку, представляющую текущий объект. |

## Замечания

Это самый простой шаблон: [`Interval`](../recurrencepattern/interval/) указывает, сколько дней находится между двумя вхождениями, и шаблон заканчивается либо на [`EndDate`](../recurrencepattern/enddate/), либо после [`Occurs`](../recurrencepattern/occurs/) повторений.

Для события, которое происходит только в рабочие дни, используйте [`WeeklyRecurrencePattern`](../weeklyrecurrencepattern/) с WeekDay.

## Примеры

В этом примере событие повторяется каждый третий день, всего пять раз.

[C#]

```csharp
appointment.Recurrence = new DailyRecurrencePattern(5, 3);

// RRULE:FREQ=DAILY;COUNT=5;INTERVAL=3;WKST=MO
Console.WriteLine(appointment.Recurrence.ToString());
```

### См. также

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


