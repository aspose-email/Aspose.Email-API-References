---
title: "RecurrenceRule.ByWeekNo"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Возвращает недели года, в которые попадают появления, в части правила iCalendar BYWEEKNO."
type: docs
weight: 90
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/byweekno/
---
## RecurrenceRule.ByWeekNo property

Возвращает недели года, в которые приходятся повторения (часть правила iCalendar BYWEEKNO).

```csharp
public ByNumberCollection ByWeekNo { get; }
```

### Property Value

Коллекция [`ByNumberCollection`](../../bynumbercollection/), принимающая значения от 1 до 53 или от -1 до -53 для обратного счёта от конца года.

## Замечания

Какая неделя считается первой, зависит от [`WeekStart`](../weekstart/). Эта часть правила действительна только для годовой частоты.

### См. также

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


