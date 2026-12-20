---
title: "MonthlyRecurrencePattern.StartOffset"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство MonthlyRecurrencePattern. Получает или задает день месяца, к которому относится событие."
type: docs
weight: 30
url: /ru/net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/startoffset/
---
## MonthlyRecurrencePattern.StartOffset property

Получает или задает день месяца, на который приходится событие.

```csharp
public int StartOffset { get; set; }
```

### Property Value

День месяца, от 1 до 31, или от -1 до -31 для обратного отсчёта от конца месяца; 0 означает, что день выбирается с помощью [`StartPosition`](../startposition/) и [`StartDay`](../startday/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Назначенное значение меньше -31 или больше 31. |

## Замечания

Месяц, который короче выбранного дня, не имеет вхождения, поэтому 31‑е создает событие только в семи месяцах года. Используйте -1 для последнего дня каждого месяца.

### См. также

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


