---
title: "Класс MapiCalendarYearlyAndMonthlyRecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiCalendarYearlyAndMonthlyRecurrencePattern. Повторение каждые N месяцев в указанный день месяца или в N‑й день недели месяца. Период, кратный 12, делает его ежегодным повторением."
type: docs
weight: 17100
url: /ru/net/aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/
---
## MapiCalendarYearlyAndMonthlyRecurrencePattern class

Повторение каждые N месяцев: в определённый день месяца или в N‑й день недели месяца. Период, кратный 12, делает его ежегодным повторением.

```csharp
public class MapiCalendarYearlyAndMonthlyRecurrencePattern : MapiCalendarRecurrencePattern
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiCalendarYearlyAndMonthlyRecurrencePattern](mapicalendaryearlyandmonthlyrecurrencepattern/)() | Инициализирует новый экземпляр класса `MapiCalendarYearlyAndMonthlyRecurrencePattern`. |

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
| override [Frequency](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/frequency/) { get; } | Получает, как часто повторяется серия: `Yearly`, когда [`Period`](./period/) кратен 12, иначе `Monthly`. |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | Получает даты вхождений, которые были изменены. |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | Получает или задает количество вхождений, используемое, когда [`EndType`](../mapicalendarrecurrencepattern/endtype/) равен `EndAfterNOccurrences`. |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | Получает или задает тип шаблона повторения. |
| override [Period](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/period/) { get; set; } | Получает или задает интервал повторения в месяцах: 12 для ежегодного повторения. |
| [Position](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/position/) { get; set; } | Получает или задает, какое появление [`DayOfWeek`](./dayofweek/) в месяце соответствует событию, например второе или последнее. |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | Получает или задает значение, указывающее, рассчитывается ли следующее вхождение от завершения предыдущего, а не от фиксированного расписания. Используется в повторяющихся задачах. |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | Получает или задает дату первого вхождения. |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | Получает или задает первый день недели. |

## Замечания

Установите интервал в месяцах с помощью [`Period`](./period/): 1 для каждого месяца, 12 для каждого года. Для фиксированного дня месяца задайте [`Day`](./day/); например, для последней пятницы задайте [`DayOfWeek`](./dayofweek/) и [`Position`](./position/). [`MapiCalendarMonthlyRecurrencePattern`](../mapicalendarmonthlyrecurrencepattern/) и [`MapiCalendarMonthlyNthRecurrencePattern`](../mapicalendarmonthlynthrecurrencepattern/) являются специализированными формами этого класса.

## Примеры

В следующем примере показано, как создать ежегодный шаблон повторения для элемента календаря MAPI.

[C#]

```csharp
// Создайте MapiCalendar
var calendar = new MapiCalendar(
    "Team Meeting",
    DateTime.Now,
    DateTime.Now.AddHours(2),
    " organizer@company.com",
    "attendee@company.com");

// Создайте ежегодный шаблон повторения (повторяется каждый год 15 января)
var yearlyPattern = new MapiCalendarYearlyAndMonthlyRecurrencePattern()
{
    Period = 12,  // 12 months = 1 year
    Day = 15,     // 15th day of the month
    StartDate = DateTime.Now,
    EndDate = DateTime.Now.AddYears(5),
    Frequency = MapiCalendarRecurrenceFrequency.Yearly,
    PatternType = MapiCalendarRecurrencePatternType.Month,
    CalendarType = MapiCalendarRecurrenceCalendarType.CAL_GREGORIAN_US
};

// Установите шаблон повторения
calendar.Recurrence = new MapiCalendarEventRecurrence()
{
    RecurrencePattern = yearlyPattern
};

// Сохраните элемент календаря
calendar.Save("yearly_meeting.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
' Create a MapiCalendar
Dim calendar As New MapiCalendar(
    "Team Meeting",
    DateTime.Now,
    DateTime.Now.AddHours(2),
    "organizer@company.com",
    "attendee@company.com")

' Create a yearly recurrence pattern (repeats every year on January 15th)
Dim yearlyPattern As New MapiCalendarYearlyAndMonthlyRecurrencePattern() With {
    .Period = 12,  ' 12 months = 1 year
    .Day = 15,     ' 15th day of the month
    .StartDate = DateTime.Now,
    .EndDate = DateTime.Now.AddYears(5),
    .Frequency = MapiCalendarRecurrenceFrequency.Yearly,
    .PatternType = MapiCalendarRecurrencePatternType.Month,
    .CalendarType = MapiCalendarRecurrenceCalendarType.CAL_GREGORIAN_US
}

' Set the recurrence pattern
calendar.Recurrence = New MapiCalendarEventRecurrence() With {
    .RecurrencePattern = yearlyPattern
}

' Save the calendar item
calendar.Save("yearly_meeting.msg", SaveOptions.DefaultMsgUnicode)
```

### См. также

* class [MapiCalendarRecurrencePattern](../mapicalendarrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


