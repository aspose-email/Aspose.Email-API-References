---
title: "Класс YearlyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.YearlyRecurrencePattern класс. Представляет шаблон ежегодного повторения события, которое происходит в определённый день заданного месяца"
type: docs
weight: 780
url: /ru/net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/
---
## YearlyRecurrencePattern class

Представляет шаблон повторения ежегодного типа: событие, которое повторяется в определённый день заданного месяца.

```csharp
public class YearlyRecurrencePattern : RecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor)() | Инициализирует новый экземпляр класса `YearlyRecurrencePattern` без выбранного месяца и дня. |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor_2)(int, CalendarMonth) | Инициализирует новый экземпляр класса `YearlyRecurrencePattern`, который повторяется в день, выбранный по дате. |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor_1)(CalendarDay, CalendarMonth, DayPosition) | Инициализирует новый экземпляр класса `YearlyRecurrencePattern`, который повторяется в день, выбранный по его позиции в месяце. |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | Получает или задаёт дату, на которую заканчивается повторение. |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | Получает или задаёт количество единиц повторения между двумя вхождениями. |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | Получает или задаёт количество повторений, после которых повторение заканчивается. |
| [StartDay](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startday/) { get; set; } | Получает или задает день недели, на который приходится событие. |
| [StartMonth](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startmonth/) { get; set; } | Получает или задает месяц, в котором происходит событие. |
| [StartOffset](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startoffset/) { get; set; } | Получает или задает день месяца, на который приходится событие. |
| [StartPosition](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startposition/) { get; set; } | Получает или задает, какое вхождение [`StartDay`](./startday/) в месяц относится к событию. |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | Получает или задаёт день, с которого начинается неделя. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | Возвращает строку, представляющую текущий объект. |

## Замечания

[`StartMonth`](./startmonth/) says which month the event falls in, and the day within that month is picked in one of two mutually exclusive ways:

* By date, through [`StartOffset`](./startoffset/): the 1st of January, or the 2nd day from the end of December.
* By position, through [`StartPosition`](./startposition/) and [`StartDay`](./startday/): the last Thursday of November.

Этот шаблон подходит для годовщин и государственных праздников, как фиксированных, так и тех, которые выпадают на определённый день недели.

## Примеры

Этот пример показывает оба способа выбора дня.

[C#]

```csharp
// Каждого 1 января
appointment.Recurrence = new YearlyRecurrencePattern(1, CalendarMonth.January);

// Последний четверг каждого ноября
appointment.Recurrence = new YearlyRecurrencePattern(
    CalendarDay.Thursday, CalendarMonth.Novemeber, DayPosition.Last);
```

### См. также

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


