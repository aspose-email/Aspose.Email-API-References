---
title: "类 RecurrenceRuleCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.RecurrenceRuleCollection class. 表示 RecurrenceRule 对象的集合"
type: docs
weight: 760
url: /zh/net/aspose.email.calendar.recurrences/recurrencerulecollection/
---
## RecurrenceRuleCollection class

表示一个 [`RecurrenceRule`](../recurrencerule/) 对象的集合。

```csharp
public class RecurrenceRuleCollection : Collection<RecurrenceRule>
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/recurrencerulecollection/add/#add)() | 创建一个新的 [`RecurrenceRule`](../recurrencerule/)，将其添加到集合并返回。 |
| [Add](../../aspose.email.calendar.recurrences/recurrencerulecollection/add/#add_1)(RecurrenceRule) | 将现有的 [`RecurrenceRule`](../recurrencerule/) 添加到集合中。 |

## 备注

对应于重复模式中 RRULE 或 EXRULE 部分的集合。

[`RRules`](../calendarrecurrence/rrules/) holds the rules that generate the occurrences of a series, and [`ExRules`](../calendarrecurrence/exrules/) the rules that take occurrences out of it. The collection is taken from the property of [`CalendarRecurrence`](../calendarrecurrence/) you need.

## 示例

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Weekly;
rule.Interval = 2;
```

### 另请参见

* class [RecurrenceRule](../recurrencerule/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


