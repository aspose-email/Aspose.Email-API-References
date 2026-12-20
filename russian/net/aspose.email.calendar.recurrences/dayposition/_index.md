---
title: "Перечисление DayPosition"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.Calendar.Recurrences.DayPosition. Указывает, какое по счёту появление дня в интервале происходит повторение, обычно в течение месяца."
type: docs
weight: 700
url: /ru/net/aspose.email.calendar.recurrences/dayposition/
---
## DayPosition enumeration

Указывает, какое появление дня в пределах интервала относится к повторению, обычно в течение месяца.

```csharp
public enum DayPosition
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Позиция не задана. |
| First | `1` | Первое появление найдено в заданном интервале. |
| Second | `2` | Второе появление найдено в заданном интервале. |
| Third | `3` | Третье появление найдено в заданном интервале. |
| Fourth | `4` | Четвёртое появление найдено в заданном интервале. |
| Last | `5` | Последнее появление найдено в заданном интервале. |

## Замечания

Позиция выбирает одно из нескольких появлений дня недели в интервале. В сочетании с [`CalendarDay`](../calendarday/) она выражает шаблоны, такие как "второй вторник месяца" или "последний рабочий день года".

Используйте это перечисление с [`StartPosition`](../monthlyrecurrencepattern/startposition/) и [`StartPosition`](../yearlyrecurrencepattern/startposition/).

## Примеры

В этом примере событие повторяется каждый месяц во второй вторник.

[C#]

```csharp
appointment.Recurrence = new MonthlyRecurrencePattern(
    DayPosition.Second, CalendarDay.Tuesday, 1);
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


