---
title: "Класс ByDay"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.ByDay class. Представляет N‑е вхождение или все вхождения указанного дня недели."
type: docs
weight: 620
url: /ru/net/aspose.email.calendar.recurrences/byday/
---
## ByDay class

Представляет N‑е (или все) вхождения указанного дня недели.

```csharp
public class ByDay
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ByDay](byday/#constructor_1)(DayOfWeek) | Инициализирует новый экземпляр класса `ByDay`, который представляет все вхождения указанного дня недели. |
| [ByDay](byday/#constructor)(int, DayOfWeek) | Инициализирует новый экземпляр класса `ByDay`, который представляет указанное вхождение дня недели. |

## Свойства

| Имя | Описание |
| --- | --- |
| [DayOfWeek](../../aspose.email.calendar.recurrences/byday/dayofweek/) { get; set; } | Получает или задает день недели. |
| [IsAllOccurrences](../../aspose.email.calendar.recurrences/byday/isalloccurrences/) { get; } | Получает значение, указывающее, представляет ли этот экземпляр каждое вхождение своего дня недели. |
| [NthOccurrence](../../aspose.email.calendar.recurrences/byday/nthoccurrence/) { get; set; } | Получает или задает n‑ое вхождение дня недели. |

## Замечания

Соответствует одному дню недели, указанному в части BYDAY правила повторения.

Можно использовать в ежемесячном или ежегодном правиле повторения для указания n‑го вхождения (или всех вхождений) указанного дня недели в месяце или году.

BYDAY=MO представляет все понедельники месяца или года. Чтобы представить все вхождения, установите [`NthOccurrence`](./nthoccurrence/) в 0.

BYDAY=2MO представляет второй понедельник месяца или года.

BYDAY=-1MO представляет последний понедельник месяца или года.

Экземпляры хранятся в [`ByDayCollection`](../bydaycollection/), который и предоставляет [`ByDay`](../recurrencerule/byday/).

## Примеры

[C#]

```csharp
// Каждый понедельник
var everyMonday = new ByDay(DayOfWeek.Monday);

// Второй вторник периода
var secondTuesday = new ByDay(2, DayOfWeek.Tuesday);

// Последняя пятница периода
var lastFriday = new ByDay(-1, DayOfWeek.Friday);
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


