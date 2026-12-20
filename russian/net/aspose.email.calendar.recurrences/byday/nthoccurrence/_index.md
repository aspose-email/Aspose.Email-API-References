---
title: "ByDay.NthOccurrence"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство ByDay. Получает или задает n‑ое повторение дня недели"
type: docs
weight: 40
url: /ru/net/aspose.email.calendar.recurrences/byday/nthoccurrence/
---
## ByDay.NthOccurrence property

Получает или задает n‑ое вхождение дня недели.

```csharp
public int NthOccurrence { get; set; }
```

### Property Value

Повторение дня недели, от -53 до 53; 0 означает все повторения.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Назначенное значение меньше -53 или больше 53. |

## Замечания

Допустимый диапазон для этого свойства — от -53 до 53.

Положительные значения представляют n‑ое повторение с начала периода, например NthOccurrence = 1 представляет первое повторение дня недели.

Отрицательные значения представляют n‑ое повторение с конца периода, например NthOccurrence = -1 представляет последнее повторение дня недели.

Когда NthOccurrence равно нулю, оно представляет все повторения указанного дня недели. Например, BYDAY=MO имеет NthOccurrence ноль и представляет все понедельники в наборе.

### См. также

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)


