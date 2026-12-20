---
title: "Класс WeeklyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.Recurrences.WeeklyRecurrencePattern. Представляет шаблон повторения еженедельного типа, событие которое повторяется в указанные дни недели."
type: docs
weight: 770
url: /ru/net/aspose.email.calendar.recurrences/weeklyrecurrencepattern/
---
## WeeklyRecurrencePattern class

Представляет шаблон повторения еженедельного типа: событие, которое повторяется в указанные дни недели.

```csharp
public class WeeklyRecurrencePattern : RecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_2)(DateTime) | Инициализирует новый экземпляр класса `WeeklyRecurrencePattern`, который заканчивается указанной датой. |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor)(int) | Инициализирует новый экземпляр класса `WeeklyRecurrencePattern`, который заканчивается после указанного количества вхождений. |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_3)(DateTime, int) | Инициализирует новый экземпляр класса `WeeklyRecurrencePattern` с указанной конечной датой и интервалом. |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_1)(int, int) | Инициализирует новый экземпляр класса `WeeklyRecurrencePattern` с указанным количеством вхождений и интервалом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Получает или задаёт дату, на которую заканчивается повторение. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Получает или задаёт количество единиц повторения между двумя вхождениями. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Получает или задаёт количество повторений, после которых повторение заканчивается. |
| [StartDays](../../aspose.email.calendar.recurrences/weeklyrecurrencepattern/startdays/) { get; set; } | Получает или задает дни недели, в которые происходит событие. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Получает или задаёт день, с которого начинается неделя. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Возвращает строку, представляющую текущий объект. |

## Замечания

Установите [`StartDays`](./startdays/) в дни, в которые происходит событие, и [`Interval`](../recurrencepattern/interval/) в количество недель между двумя повторениями. Если [`StartDays`](./startdays/) не задан, событие повторяется в тот день недели, в который произошло его первое вхождение.

Коллективные значения [`CalendarDay`](../calendarday/), такие как WeekDay, представляют целую группу дней и покрывают типичный случай события в каждый рабочий день.

## Примеры

В этом примере встреча повторяется каждый понедельник и четверг в течение восьми недель.

[C#]

```csharp
var pattern = new WeeklyRecurrencePattern(8);
pattern.StartDays = new[] { CalendarDay.Monday, CalendarDay.Thursday };
appointment.Recurrence = pattern;
```

### См. также

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


