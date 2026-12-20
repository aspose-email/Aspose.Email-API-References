---
title: "Класс RecurrenceRuleCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.RecurrenceRuleCollection класс. Представляет коллекцию объектов RecurrenceRule."
type: docs
weight: 760
url: /ru/net/aspose.email.calendar.recurrences/recurrencerulecollection/
---
## RecurrenceRuleCollection class

Представляет коллекцию объектов [`RecurrenceRule`](../recurrencerule/).

```csharp
public class RecurrenceRuleCollection : Collection<RecurrenceRule>
```

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/recurrencerulecollection/add/#add)() | Создаёт новый [`RecurrenceRule`](../recurrencerule/), добавляет его в коллекцию и возвращает его. |
| [Add](../../aspose.email.calendar.recurrences/recurrencerulecollection/add/#add_1)(RecurrenceRule) | Добавляет существующий [`RecurrenceRule`](../recurrencerule/) в коллекцию. |

## Замечания

Соответствует коллекции частей RRULE или EXRULE шаблона повторения.

[`RRules`](../calendarrecurrence/rrules/) holds the rules that generate the occurrences of a series, and [`ExRules`](../calendarrecurrence/exrules/) the rules that take occurrences out of it. The collection is taken from the property of [`CalendarRecurrence`](../calendarrecurrence/) you need.

## Примеры

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Weekly;
rule.Interval = 2;
```

### См. также

* class [RecurrenceRule](../recurrencerule/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


