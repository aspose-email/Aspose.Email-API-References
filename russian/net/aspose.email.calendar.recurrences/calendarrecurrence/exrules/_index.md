---
title: "CalendarRecurrence.ExRules"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство CalendarRecurrence. Получает правила, которые исключают события из серии, части iCalendar EXRULE."
type: docs
weight: 60
url: /ru/net/aspose.email.calendar.recurrences/calendarrecurrence/exrules/
---
## CalendarRecurrence.ExRules property

Получает правила, которые исключают события из серии (части iCalendar EXRULE).

```csharp
public RecurrenceRuleCollection ExRules { get; }
```

### Property Value

[`RecurrenceRuleCollection`](../../recurrencerulecollection/), который пуст для нового повторения.

## Замечания

Исключающее правило удаляет даты, которые оно генерирует, из тех, что созданы [`RRules`](../rrules/), что позволяет выразить шаблон вроде "каждый день, кроме первого дня месяца". EXRULE устарел в RFC 5545, поэтому предпочтительно использовать [`ExDates`](../exdates/), когда даты известны.

### См. также

* class [RecurrenceRuleCollection](../../recurrencerulecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


