---
title: "Класс MapiCalendarRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarRecurrencePattern. Базовый класс шаблонов повторения, определяющий, как часто серия повторяется, с какого момента и до какого."
type: docs
weight: 16990
url: /ru/net/aspose.email.mapi/mapicalendarrecurrencepattern/
---
## MapiCalendarRecurrencePattern class

Базовый класс шаблонов повторения: как часто повторяется серия, с какого момента и до какого.

```csharp
public abstract class MapiCalendarRecurrencePattern
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | Получает или задает систему календаря повторения. |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | Получает исходные даты вхождений, которые были удалены или изменены. |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | Получает или задает дату последнего появления, используемую, когда [`EndType`](./endtype/) имеет значение `EndAfterDate`. |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | Получает или задает способ завершения серии. |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | Получает исключения серии: вхождения, детали которых были изменены. |
| virtual [Frequency](../../aspose.email.mapi/mapicalendarrecurrencepattern/frequency/) { get; } | Получает частоту повторения серии. |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | Получает даты вхождений, которые были изменены. |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | Получает или задает количество появлений, используемое, когда [`EndType`](./endtype/) имеет значение `EndAfterNOccurrences`. |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | Получает или задает тип шаблона повторения. |
| abstract [Period](../../aspose.email.mapi/mapicalendarrecurrencepattern/period/) { get; set; } | Получает или задает интервал повторения в единицах шаблона (дни, недели или месяцы). |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | Получает или задает значение, указывающее, рассчитывается ли следующее вхождение от завершения предыдущего, а не от фиксированного расписания. Используется в повторяющихся задачах. |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | Получает или задает дату первого вхождения. |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | Получает или задает первый день недели. |

## Замечания

Используйте один из производных классов: [`MapiCalendarDailyRecurrencePattern`](../mapicalendardailyrecurrencepattern/), [`MapiCalendarWeeklyRecurrencePattern`](../mapicalendarweeklyrecurrencepattern/), [`MapiCalendarMonthlyRecurrencePattern`](../mapicalendarmonthlyrecurrencepattern/), [`MapiCalendarMonthlyNthRecurrencePattern`](../mapicalendarmonthlynthrecurrencepattern/) или [`MapiCalendarYearlyAndMonthlyRecurrencePattern`](../mapicalendaryearlyandmonthlyrecurrencepattern/), либо создайте шаблон из правила iCalendar с помощью [`MapiCalendarRecurrencePatternFactory`](../mapicalendarrecurrencepatternfactory/).

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


