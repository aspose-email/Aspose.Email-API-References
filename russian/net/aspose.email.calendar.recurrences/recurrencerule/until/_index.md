---
title: "RecurrenceRule.Until"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Получает или задаёт дату, на которую заканчивается повторение."
type: docs
weight: 160
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/until/
---
## RecurrenceRule.Until property

Получает или задаёт дату, на которую заканчивается повторение.

```csharp
public DateTime Until { get; set; }
```

### Property Value

Последняя дата, на которую может выпасть появление; по умолчанию — MaxValue.

## Замечания

Установка этого свойства также задает [`EndType`](../endtype/) значение Until. Оно записывается в часть правила iCalendar UNTIL, которая не может присутствовать вместе с COUNT, поэтому последующее присвоение [`Count`](../count/) заменяет этот способ завершения правила.

### См. также

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


