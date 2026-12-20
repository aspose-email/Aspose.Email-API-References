---
title: "Класс DateCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Calendar.Recurrences.DateCollection класс. Представляет коллекцию значений DateTime"
type: docs
weight: 690
url: /ru/net/aspose.email.calendar.recurrences/datecollection/
---
## DateCollection class

Представляет коллекцию значений DateTime.

```csharp
public class DateCollection : List<DateTime>
```

## Замечания

Соответствует частям RDATE и EXDATE шаблона повторения, которые перечисляют отдельные даты, а не описывают правило. [`RDates`](../calendarrecurrence/rdates/) содержит даты, которые нужно добавить в серию, а [`ExDates`](../calendarrecurrence/exdates/) — те, которые следует исключить.

Он наследуется от List, поэтому доступны все операции со списком, такие как `Add`, `Remove`, `Count` и индексация. Коллекцию нельзя создать напрямую; возьмите её из свойства [`CalendarRecurrence`](../calendarrecurrence/), которое вам нужно.

## Примеры

В этом примере одна дата исключается из ежедневной серии.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Daily;
recurrence.ExDates.Add(new DateTime(2026, 11, 3));
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


