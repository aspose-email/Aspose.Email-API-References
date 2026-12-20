---
title: "Класс MapiCalendarDailyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarDailyRecurrencePattern. Повторение, которое происходит каждые N дней или в выбранные дни недели"
type: docs
weight: 16870
url: /ru/net/aspose.email.mapi/mapicalendardailyrecurrencepattern/
---
## MapiCalendarDailyRecurrencePattern class

Повторение, которое происходит каждые N дней или в выбранные дни недели.

```csharp
public sealed class MapiCalendarDailyRecurrencePattern : MapiCalendarRecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendarDailyRecurrencePattern](mapicalendardailyrecurrencepattern/)() | Инициализирует новый экземпляр класса `MapiCalendarDailyRecurrencePattern`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | Получает или задает систему календаря повторения. |
| [DayOfWeek](../../aspose.email.mapi/mapicalendardailyrecurrencepattern/dayofweek/) { get; set; } | Получает или задает дни недели, в которые происходит событие, для повторения в выбранные будние дни. |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | Получает исходные даты вхождений, которые были удалены или изменены. |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | Получает или задает дату последнего вхождения, используемую, когда [`EndType`](../mapicalendarrecurrencepattern/endtype/) равен `EndAfterDate`. |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | Получает или задает способ завершения серии. |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | Получает исключения серии: вхождения, детали которых были изменены. |
| virtual [Frequency](../../aspose.email.mapi/mapicalendarrecurrencepattern/frequency/) { get; } | Получает частоту повторения серии. |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | Получает даты вхождений, которые были изменены. |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | Получает или задает количество вхождений, используемое, когда [`EndType`](../mapicalendarrecurrencepattern/endtype/) равен `EndAfterNOccurrences`. |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | Получает или задает тип шаблона повторения. |
| override [Period](../../aspose.email.mapi/mapicalendardailyrecurrencepattern/period/) { get; set; } | Получает или задает интервал повторения в днях. |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | Получает или задает значение, указывающее, рассчитывается ли следующее вхождение от завершения предыдущего, а не от фиксированного расписания. Используется в повторяющихся задачах. |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | Получает или задает дату первого вхождения. |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | Получает или задает первый день недели. |

## Замечания

[`Period`](./period/) is the interval in days. To repeat on working days only, set [`DayOfWeek`](./dayofweek/) to the days of the week instead.

### См. также

* class [MapiCalendarRecurrencePattern](../mapicalendarrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


