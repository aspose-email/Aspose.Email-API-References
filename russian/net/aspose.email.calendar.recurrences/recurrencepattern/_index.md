---
title: "Класс RecurrencePattern"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.RecurrencePattern класс. Представляет шаблон повторения — правило, по которому событие повторяется"
type: docs
weight: 740
url: /ru/net/aspose.email.calendar.recurrences/recurrencepattern/
---
## RecurrencePattern class

Представляет шаблон повторения: правило, по которому событие повторяется.

```csharp
public abstract class RecurrencePattern
```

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
| [explicit operator](../../aspose.email.calendar.recurrences/recurrencepattern/op_explicit/) | Преобразует строковое представление правила повторения в формате iCalendar в `RecurrencePattern`. |

## Замечания

Этот абстрактный класс хранит настройки, которые имеет каждый шаблон — как часто он повторяется и когда прекращается. Не создавайте его напрямую; используйте производный класс, соответствующий необходимой вам частоте:

* [`DailyRecurrencePattern`](../dailyrecurrencepattern/) for an event that repeats every day or every few days.
* [`WeeklyRecurrencePattern`](../weeklyrecurrencepattern/) for an event that repeats on given days of the week.
* [`MonthlyRecurrencePattern`](../monthlyrecurrencepattern/) for an event that repeats on a day of the month.
* [`YearlyRecurrencePattern`](../yearlyrecurrencepattern/) for an event that repeats on a day of a given month.

Шаблон заканчивается либо на [`EndDate`](./enddate/), либо после [`Occurs`](./occurs/) повторений; задайте один из двух параметров, но не оба. Присвойте шаблон [`Recurrence`](../../aspose.email.calendar/appointment/recurrence/), чтобы превратить отдельное событие в серию, где [`StartDate`](../../aspose.email.calendar/appointment/startdate/) определяет первое событие.

[`ToString`](./tostring/) renders the pattern as an iCalendar RRULE, and the explicit conversion from String parses one back.

## Примеры

В этом примере встреча повторяется каждую вторую неделю, всего десять раз.

[C#]

```csharp
appointment.Recurrence = new WeeklyRecurrencePattern(10, 2);

// RRULE:FREQ=WEEKLY;COUNT=10;INTERVAL=2;WKST=MO
Console.WriteLine(appointment.Recurrence.ToString());
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


