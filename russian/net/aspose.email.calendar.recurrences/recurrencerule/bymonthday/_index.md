---
title: "RecurrenceRule.ByMonthDay"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Получает дни месяца, на которые выпадают повторения, часть правила iCalendar BYMONTHDAY."
type: docs
weight: 60
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/bymonthday/
---
## RecurrenceRule.ByMonthDay property

Возвращает дни месяца, на которые приходятся повторения (часть правила iCalendar BYMONTHDAY).

```csharp
public ByNumberCollection ByMonthDay { get; }
```

### Property Value

Коллекция [`ByNumberCollection`](../../bynumbercollection/), принимающая значения от 1 до 31 или от -1 до -31 для обратного отсчёта от конца месяца.

## Замечания

День, которого нет в данном месяце, пропускается, поэтому 31 не приводит к появлению события в феврале.

### См. также

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


