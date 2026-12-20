---
title: "RecurrencePattern.Interval"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrencePattern. Получает или задает количество единиц повторения между двумя повторениями."
type: docs
weight: 20
url: /ru/net/aspose.email.calendar.recurrences/recurrencepattern/interval/
---
## RecurrencePattern.Interval property

Получает или задаёт количество единиц повторения между двумя вхождениями.

```csharp
public int Interval { get; set; }
```

### Property Value

Интервал в единицах частоты шаблона, например 2 для каждой второй недели, или -1, когда интервал не установлен, что календарь интерпретирует как каждую единицу.

## Замечания

Единица зависит от производного класса: дни для [`DailyRecurrencePattern`](../../dailyrecurrencepattern/), недели для [`WeeklyRecurrencePattern`](../../weeklyrecurrencepattern/), и т.д.

### См. также

* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


