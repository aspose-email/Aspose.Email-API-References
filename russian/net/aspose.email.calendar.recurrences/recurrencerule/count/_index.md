---
title: "RecurrenceRule.Count"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RecurrenceRule. Возвращает или задает количество событий, после которых повторение заканчивается."
type: docs
weight: 110
url: /ru/net/aspose.email.calendar.recurrences/recurrencerule/count/
---
## RecurrenceRule.Count property

Получает или задаёт количество повторений, после которых повторение заканчивается.

```csharp
public int Count { get; set; }
```

### Property Value

Положительное число событий, включая первое.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | Назначаемое значение меньше или равно нулю. |

## Замечания

Установка этого свойства также задает [`EndType`](../endtype/) в значение Count. Оно записывается в часть правила iCalendar COUNT, которая не может использоваться одновременно с UNTIL, поэтому последующее присвоение [`Until`](../until/) заменяет этот способ завершения правила.

### См. также

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


