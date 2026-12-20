---
title: "Класс ByNumberCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Calendar.Recurrences.ByNumberCollection. Представляет набор месяцев, недель, дней, часов, минут или секунд в правиле повторения"
type: docs
weight: 640
url: /ru/net/aspose.email.calendar.recurrences/bynumbercollection/
---
## ByNumberCollection class

Представляет набор месяцев, недель, дней, часов, минут или секунд в правиле повторения.

```csharp
public class ByNumberCollection : List<int>
```

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/bynumbercollection/add/#add)(int) | Добавляет месяц, неделю, день, час, минуту или секунду в коллекцию. |
| [Add](../../aspose.email.calendar.recurrences/bynumbercollection/add/#add_2)(int[]) | Добавляет несколько месяцев, недель, дней, часов, минут или секунд в коллекцию одновременно. |

## Замечания

Соответствует различным частям BYXXX, таким как BYMONTH или BYMONTHDAY, правила повторения.

Большинство свойств ByXXX из [`RecurrenceRule`](../recurrencerule/) реализованы как ByNumberCollection.

Каждый экземпляр знает диапазон, допускаемый его единицей времени, и отклоняет значения вне этого диапазона, поэтому коллекция месяцев принимает значения от 1 до 12, а коллекция минут — от 0 до 59. Коллекцию нельзя создать напрямую; возьмите её из свойства нужного [`RecurrenceRule`](../recurrencerule/).

## Примеры

В этом примере событие повторяется 1‑го и 15‑го января и июля.

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Yearly;
rule.ByMonth.Add(new[] { 1, 7 });
rule.ByMonthDay.Add(new[] { 1, 15 });
```

### См. также

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


