---
title: "Класс CalendarRecurrence"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.CalendarRecurrence class. Представляет полное повторение iCalendar, правила и отдельные даты, которые вместе определяют, когда происходит серия событий"
type: docs
weight: 670
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/
---
## CalendarRecurrence class

Представляет полное повторение iCalendar: правила и отдельные даты, которые вместе определяют, когда происходит серия событий.

```csharp
public class CalendarRecurrence : IEquatable<CalendarRecurrence>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [CalendarRecurrence](calendarrecurrence/#constructor)() | Инициализирует новый пустой экземпляр класса `CalendarRecurrence`. |
| [CalendarRecurrence](calendarrecurrence/#constructor_1)(string) | Инициализирует новый экземпляр класса `CalendarRecurrence` из шаблона повторения iCalendar. |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/calendarrecurrence/enddate/) { get; set; } | Получает или задает дату, на которую заканчивается первое событие. |
| [ExDates](../../aspose.email.calendar.recurrences/calendarrecurrence/exdates/) { get; } | Получает отдельные даты, исключённые из серии (части iCalendar EXDATE). |
| [ExRules](../../aspose.email.calendar.recurrences/calendarrecurrence/exrules/) { get; } | Получает правила, которые исключают события из серии (части iCalendar EXRULE). |
| [RDates](../../aspose.email.calendar.recurrences/calendarrecurrence/rdates/) { get; } | Получает отдельные даты, добавленные в серию (части iCalendar RDATE). |
| [RRules](../../aspose.email.calendar.recurrences/calendarrecurrence/rrules/) { get; } | Получает правила, генерирующие события серии (части iCalendar RRULE). |
| [StartDate](../../aspose.email.calendar.recurrences/calendarrecurrence/startdate/) { get; set; } | Получает или задает дату, с которой начинается серия. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromiCalendar](../../aspose.email.calendar.recurrences/calendarrecurrence/fromicalendar/)(string) | Создаёт повторение из шаблона повторения iCalendar. |
| static [FromRecurrence](../../aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/#fromrecurrence)(string) | Создаёт повторение из XML‑шаблона повторения, используемого Microsoft Exchange Web Services. |
| static [FromRecurrence](../../aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/#fromrecurrence_1)(XmlElement) | Создаёт повторение из XmlElement, содержащего XML‑шаблон повторения, используемый Microsoft Exchange Web Services. |
| virtual [Equals](../../aspose.email.calendar.recurrences/calendarrecurrence/equals/#equals)(CalendarRecurrence) | Определяет, равен ли указанный `CalendarRecurrence` этому экземпляру. |
| override [Equals](../../aspose.email.calendar.recurrences/calendarrecurrence/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences)() | Генерирует каждое событие серии, начиная с её даты начала. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_1)(int) | Генерирует первые события серии, не более запрошенного количества. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_2)(DateTime, DateTime) | Генерирует события серии, попадающие в указанный диапазон дат. |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_3)(DateTime, DateTime, int) | Генерирует события серии, попадающие в указанный диапазон дат, не более запрошенного количества. |
| override [GetHashCode](../../aspose.email.calendar.recurrences/calendarrecurrence/gethashcode/)() | Возвращает хеш‑код этого экземпляра. |
| [ToiCalendar](../../aspose.email.calendar.recurrences/calendarrecurrence/toicalendar/)() | Возвращает повторение в виде текста iCalendar. |
| [operator ==](../../aspose.email.calendar.recurrences/calendarrecurrence/op_equality/) | Определяет, равны ли два повторения. |
| [operator !=](../../aspose.email.calendar.recurrences/calendarrecurrence/op_inequality/) | Определяет, не равны ли два повторения. |

## Замечания

Повторение состоит из четырёх частей, каждая из которых может содержать несколько записей:

* [`RRules`](./rrules/) — the rules that generate the occurrences (the iCalendar RRULE parts).
* [`ExRules`](./exrules/) — the rules that take occurrences out again (EXRULE).
* [`RDates`](./rdates/) — single dates added to the series (RDATE).
* [`ExDates`](./exdates/) — single dates left out of the series (EXDATE).

[`StartDate`](./startdate/) is the date the series starts from and must be set before any occurrence can be worked out. Call one of the `GenerateOccurrences` overloads to get the dates the series falls on, and [`ToiCalendar`](./toicalendar/) to write the recurrence back as iCalendar text.

Этот класс полностью моделирует повторение, что делает его более мощным и более подробным, чем семейство [`RecurrencePattern`](../recurrencepattern/), используемое [`Recurrence`](../../aspose.email.calendar/appointment/recurrence/).

## Примеры

В этом примере перечислены первые пять событий, происходящих каждый второй вторник.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
recurrence.StartDate = new DateTime(2026, 11, 3);

var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Weekly;
rule.Interval = 2;
rule.ByDay.Add(DayOfWeek.Tuesday);

foreach (DateTime date in recurrence.GenerateOccurrences(5))
{
    Console.WriteLine(date.ToShortDateString());
}
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


