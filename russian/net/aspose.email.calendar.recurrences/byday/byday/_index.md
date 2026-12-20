---
title: "ByDay.ByDay"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор ByDay. Инициализирует новый экземпляр класса ByDay, который представляет все вхождения указанного дня недели."
type: docs
weight: 10
url: /ru/net/aspose.email.calendar.recurrences/byday/byday/
---
## ByDay(DayOfWeek) {#constructor_1}

Инициализирует новый экземпляр класса [`ByDay`](../), который представляет все вхождения указанного дня недели.

```csharp
public ByDay(DayOfWeek dayOfWeek)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | День недели. |

## Замечания

[`NthOccurrence`](../nthoccurrence/) is set to 0, so every such day in the period matches.

### См. также

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)

---

## ByDay(int, DayOfWeek) {#constructor}

Инициализирует новый экземпляр класса [`ByDay`](../), который представляет указанное вхождение дня недели.

```csharp
public ByDay(int nthOccurrence, DayOfWeek dayOfWeek)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| nthOccurrence | Int32 | Повторение дня недели, от -53 до 53; 0 означает все повторения. |
| dayOfWeek | DayOfWeek | День недели. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | *nthOccurrence* меньше -53 или больше 53. |

### См. также

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)


