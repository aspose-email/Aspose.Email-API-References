---
title: "Класс MonthlyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.Recurrences.MonthlyRecurrencePattern. Представляет шаблон повторения типа «ежемесячный», событие, которое повторяется в определённый день месяца."
type: docs
weight: 730
url: /ru/net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/
---
## MonthlyRecurrencePattern class

Представляет шаблон повторения ежемесячного типа: событие, которое повторяется в определённый день месяца.

```csharp
public class MonthlyRecurrencePattern : RecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor)() | Инициализирует новый экземпляр класса `MonthlyRecurrencePattern` без выбранного дня. |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor_2)(int, int) | Инициализирует новый экземпляр класса `MonthlyRecurrencePattern`, который повторяется в день, выбранный по дате. |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor_1)(DayPosition, CalendarDay, int) | Инициализирует новый экземпляр класса `MonthlyRecurrencePattern`, который повторяется в день, выбранный по его позиции в месяце. |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Получает или задаёт дату, на которую заканчивается повторение. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Получает или задаёт количество единиц повторения между двумя вхождениями. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Получает или задаёт количество повторений, после которых повторение заканчивается. |
| [StartDay](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startday/) { get; set; } | Получает или задает день недели, на который приходится событие. |
| [StartOffset](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startoffset/) { get; set; } | Получает или задает день месяца, на который приходится событие. |
| [StartPosition](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startposition/) { get; set; } | Получает или задает, какое вхождение [`StartDay`](./startday/) в месяц относится к событию. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Получает или задаёт день, с которого начинается неделя. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Возвращает строку, представляющую текущий объект. |

## Замечания

Ежемесячный шаблон выбирает день одним из двух способов, и эти два способа взаимно исключают друг друга:

* By date, through [`StartOffset`](./startoffset/): the 15th of the month, or the 2nd from its end.
* By position, through [`StartPosition`](./startposition/) and [`StartDay`](./startday/): the second Tuesday, or the last working day.

[`Interval`](../recurrencepattern/interval/) says how many months lie between two occurrences, so an interval of three gives a quarterly event.

## Примеры

Этот пример показывает оба способа выбора дня.

[C#]

```csharp
// 15‑е число каждого месяца
appointment.Recurrence = new MonthlyRecurrencePattern(15, 1);

// Последняя пятница каждого третьего месяца
appointment.Recurrence = new MonthlyRecurrencePattern(
    DayPosition.Last, CalendarDay.Friday, 3);
```

### См. также

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


