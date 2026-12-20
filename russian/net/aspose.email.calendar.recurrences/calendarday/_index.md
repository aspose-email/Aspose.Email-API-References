---
title: "Перечисление CalendarDay"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.CalendarDay перечисление. Представляет день недели, на который выпадает повторение."
type: docs
weight: 650
url: /ru/net/aspose.email.calendar.recurrences/calendarday/
---
## CalendarDay enumeration

Представляет день недели, в который происходит повторение.

```csharp
public enum CalendarDay
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | День не установлен. |
| Monday | `1` | Понедельник. |
| Tuesday | `2` | Вторник. |
| Wednesday | `3` | Среда. |
| Thursday | `4` | Четверг. |
| Friday | `5` | Пятница. |
| Saturday | `6` | Суббота. |
| Sunday | `7` | Воскресенье. |
| Day | `8` | Представляет все дни недели: SU,MO,TU,WE,TH,FR,SA. |
| WeekDay | `9` | Представляет будние дни недели: MO,TU,WE,TH,FR. |
| WeekendDay | `10` | Представляет выходные дни недели: SU,SA. |

## Замечания

Помимо семи будних дней, перечисление имеет три коллективных значения — Day, WeekDay и WeekendDay — которые обозначают группу дней, а не отдельный день. Они делают возможным такой шаблон, как \"последний рабочий день месяца\".

Используйте это перечисление с [`StartDays`](../weeklyrecurrencepattern/startdays/), [`StartDay`](../monthlyrecurrencepattern/startday/), [`StartDay`](../yearlyrecurrencepattern/startday/) и [`WeekStart`](../recurrencepattern/weekstart/).

## Примеры

В этом примере событие повторяется каждый рабочий день в течение четырёх недель.

[C#]

```csharp
var pattern = new WeeklyRecurrencePattern(4);
pattern.StartDays = new[] { CalendarDay.WeekDay };
appointment.Recurrence = pattern;
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


