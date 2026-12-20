---
title: "Класс MapiCalendarMonthlyNthRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarMonthlyNthRecurrencePattern. Повторение в N‑й день недели каждого N‑го месяца, например второй понедельник каждого месяца"
type: docs
weight: 16920
url: /ru/net/aspose.email.mapi/mapicalendarmonthlynthrecurrencepattern/
---
## MapiCalendarMonthlyNthRecurrencePattern class

Повторение в N‑й день недели каждого из N месяцев, например «второй понедельник каждого месяца».

```csharp
public sealed class MapiCalendarMonthlyNthRecurrencePattern : 
    MapiCalendarYearlyAndMonthlyRecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendarMonthlyNthRecurrencePattern](mapicalendarmonthlynthrecurrencepattern/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | Получает или задает систему календаря повторения. |
| [Day](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/day/) { get; set; } | Получает или задает день месяца, в который происходит событие. |
| [DayOfWeek](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/dayofweek/) { get; set; } | Получает или задает дни недели, в которые происходит событие, для повторения в N‑й день недели месяца. |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | Получает исходные даты вхождений, которые были удалены или изменены. |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | Получает или задает дату последнего вхождения, используемую, когда [`EndType`](../mapicalendarrecurrencepattern/endtype/) равен `EndAfterDate`. |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | Получает или задает способ завершения серии. |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | Получает исключения серии: вхождения, детали которых были изменены. |
| override [Frequency](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/frequency/) { get; } | Получает, как часто повторяется серия: `Yearly`, когда [`Period`](../mapicalendaryearlyandmonthlyrecurrencepattern/period/) является кратным 12, иначе `Monthly`. |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | Получает даты вхождений, которые были изменены. |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | Получает или задает количество вхождений, используемое, когда [`EndType`](../mapicalendarrecurrencepattern/endtype/) равен `EndAfterNOccurrences`. |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | Получает или задает тип шаблона повторения. |
| override [Period](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/period/) { get; set; } | Получает или задает интервал повторения в месяцах: 12 для ежегодного повторения. |
| [Position](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/position/) { get; set; } | Получает или задает, какое появление [`DayOfWeek`](../mapicalendaryearlyandmonthlyrecurrencepattern/dayofweek/) в месяце относится к событию, например второе или последнее. |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | Получает или задает значение, указывающее, рассчитывается ли следующее вхождение от завершения предыдущего, а не от фиксированного расписания. Используется в повторяющихся задачах. |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | Получает или задает дату первого вхождения. |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | Получает или задает первый день недели. |

## Замечания

Установите день с помощью [`DayOfWeek`](../mapicalendaryearlyandmonthlyrecurrencepattern/dayofweek/), какое его вхождение с помощью [`Position`](../mapicalendaryearlyandmonthlyrecurrencepattern/position/) и интервал в месяцах с помощью [`Period`](../mapicalendaryearlyandmonthlyrecurrencepattern/period/).

### См. также

* class [MapiCalendarYearlyAndMonthlyRecurrencePattern](../mapicalendaryearlyandmonthlyrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


