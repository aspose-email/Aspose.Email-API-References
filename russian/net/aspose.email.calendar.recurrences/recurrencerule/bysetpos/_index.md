---
title: "RecurrenceRule.BySetPos"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Возвращает позиции внутри набора событий, которые другие части правила формируют в части iCalendar BYSETPOS."
type: docs
weight: 80
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/bysetpos/
---
## RecurrenceRule.BySetPos property

Возвращает позиции в наборе повторений, которые генерируют другие части правила (часть правила iCalendar BYSETPOS).

```csharp
public ByNumberCollection BySetPos { get; }
```

### Property Value

Коллекция [`ByNumberCollection`](../../bynumbercollection/), принимающая значения от 1 до 366 или от -1 до -366 для обратного счёта от конца набора.

## Замечания

Эта часть правила применяется последней, после всех остальных частей ByXXX, что делает возможным шаблон, например «предпоследний рабочий день месяца».

### См. также

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


