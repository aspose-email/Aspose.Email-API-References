---
title: "YearlyRecurrencePattern.StartOffset"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство YearlyRecurrencePattern. Получает или задает день месяца, в который происходит событие."
type: docs
weight: 40
url: /ru/net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/startoffset/
---
## YearlyRecurrencePattern.StartOffset property

Получает или задает день месяца, на который приходится событие.

```csharp
public int StartOffset { get; set; }
```

### Property Value

День месяца, от 1 до 31, или от -1 до -31 для обратного отсчёта от конца месяца; 0 означает, что день выбирается с помощью [`StartPosition`](../startposition/) и [`StartDay`](../startday/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Назначенное значение меньше -31 или больше 31, либо [`StartPosition`](../startposition/) или [`StartDay`](../startday/) уже установлены. |

## Замечания

Месяц, короче выбранного дня, не имеет вхождений, поэтому 30 февраля никогда не приводит к событию.

### См. также

* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


