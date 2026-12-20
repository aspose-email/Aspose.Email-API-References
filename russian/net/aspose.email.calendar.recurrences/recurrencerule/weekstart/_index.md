---
title: "RecurrenceRule.WeekStart"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Получает или задаёт день, с которого начинается неделя."
type: docs
weight: 170
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/weekstart/
---
## RecurrenceRule.WeekStart property

Получает или задаёт день, с которого начинается неделя.

```csharp
public DayOfWeek WeekStart { get; set; }
```

### Property Value

Значение DayOfWeek; по умолчанию — Monday.

## Замечания

Это значение записывается в часть правила iCalendar WKST. Оно имеет значение для еженедельного правила, у которого [`Interval`](../interval/) больше единицы, и для [`ByWeekNo`](../byweekno/), поскольку оба считают недели, начиная с этого дня.

### См. также

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


