---
title: "Класс ByDayCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.Recurrences.ByDayCollection. Представляет коллекцию объектов ByDay."
type: docs
weight: 630
url: /ru/net/aspose.email.calendar.recurrences/bydaycollection/
---
## ByDayCollection class

Представляет коллекцию объектов [`ByDay`](../byday/).

```csharp
public class ByDayCollection : Collection<ByDay>
```

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add)(ByDay) | Добавляет [`ByDay`](../byday/) в коллекцию. |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add_2)(DayOfWeek) | Создает [`ByDay`](../byday/), который представляет все вхождения указанного дня недели и добавляет его в коллекцию. |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add_1)(int, DayOfWeek) | Создает [`ByDay`](../byday/) для указанного вхождения дня недели и добавляет его в коллекцию. |
| [Contains](../../aspose.email.calendar.recurrences/bydaycollection/contains/#contains_1)(DayOfWeek) | Возвращает значение, указывающее, присутствует ли указанный день недели в коллекции. |

## Замечания

Соответствует части BYDAY правила повторения.

Правило BYDAY задает список дней недели для ежемесячного или ежегодного правила повторения.

Для каждого дня недели можно указать конкретное N‑ое вхождение или все вхождения.

Возьмите коллекцию из [`ByDay`](../recurrencerule/byday/) и добавьте в неё элементы с помощью одной из перегрузок `Add`.

## Примеры

В этом примере событие повторяется в последнюю пятницу каждого месяца.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Monthly;
rule.ByDay.Add(-1, DayOfWeek.Friday);
```

### См. также

* class [ByDay](../byday/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


