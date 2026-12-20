---
title: "RecurrenceRule.BySecond"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Возвращает секунды в минуте, на которые попадают события согласно части правила iCalendar BYSECOND."
type: docs
weight: 70
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/bysecond/
---
## RecurrenceRule.BySecond property

Возвращает секунды в минуте, на которые приходятся повторения (часть правила iCalendar BYSECOND).

```csharp
public ByNumberCollection BySecond { get; }
```

### Property Value

Коллекция [`ByNumberCollection`](../../bynumbercollection/), принимающая значения от 0 до 59.

## Замечания

Добавление секунд к правилу, частота которого крупнее секунды, расширяет набор событий, поэтому ежедневное правило с двумя указанными секундами генерирует два события в день.

### См. также

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


