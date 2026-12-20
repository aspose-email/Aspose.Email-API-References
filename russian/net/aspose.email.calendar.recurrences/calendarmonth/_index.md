---
title: "Перечисление CalendarMonth"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.Recurrences.CalendarMonth. Представляет календарный месяц, в который попадает ежегодное повторение."
type: docs
weight: 660
url: /ru/net/aspose.email.calendar.recurrences/calendarmonth/
---
## CalendarMonth enumeration

Представляет календарный месяц, в котором происходит ежегодное повторение.

```csharp
public enum CalendarMonth
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Месяц не задан. |
| January | `1` | Январь. |
| February | `2` | Февраль. |
| March | `3` | Март. |
| April | `4` | Апрель. |
| May | `5` | Май. |
| June | `6` | Июнь. |
| July | `7` | Июль. |
| August | `8` | Август. |
| September | `9` | Сентябрь. |
| October | `10` | Октябрь. |
| Novemeber | `11` | Ноябрь. |
| December | `12` | Декабрь. |

## Замечания

Используйте это перечисление с [`StartMonth`](../yearlyrecurrencepattern/startmonth/). Числовые значения соответствуют месяцам, как они пронумерованы в iCalendar, поэтому январь — 1, а декабрь — 12.

## Примеры

В этом примере событие повторяется в первый день каждого января.

[C#]

```csharp
appointment.Recurrence = new YearlyRecurrencePattern(1, CalendarMonth.January);
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


