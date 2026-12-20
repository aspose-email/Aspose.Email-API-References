---
title: "RecurrenceRule.Interval"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Получает или задаёт количество единиц частоты между двумя появлениями."
type: docs
weight: 150
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/interval/
---
## RecurrenceRule.Interval property

Получает или задает количество единиц частоты между двумя повторениями.

```csharp
public int Interval { get; set; }
```

### Property Value

Положительное число, например 2 при еженедельной частоте для каждой второй недели; по умолчанию — 1.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | Назначаемое значение меньше или равно нулю. |

## Замечания

Интервал записывается в часть правила iCalendar INTERVAL и считается в единице, заданной [`Frequency`](../frequency/).

### См. также

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


