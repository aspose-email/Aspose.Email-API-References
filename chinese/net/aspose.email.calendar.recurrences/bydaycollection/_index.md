---
title: "类 ByDayCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.ByDayCollection 类。表示 ByDay 对象的集合。"
type: docs
weight: 630
url: /zh/net/aspose.email.calendar.recurrences/bydaycollection/
---
## ByDayCollection class

表示一个 [`ByDay`](../byday/) 对象的集合。

```csharp
public class ByDayCollection : Collection<ByDay>
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add)(ByDay) | 向集合中添加一个 [`ByDay`](../byday/)。 |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add_2)(DayOfWeek) | 创建一个 [`ByDay`](../byday/)，该对象表示指定星期几的所有出现，并将其添加到集合中。 |
| [Add](../../aspose.email.calendar.recurrences/bydaycollection/add/#add_1)(int, DayOfWeek) | 为指定的星期几出现次数创建一个[`ByDay`](../byday/)，并将其添加到集合中。 |
| [Contains](../../aspose.email.calendar.recurrences/bydaycollection/contains/#contains_1)(DayOfWeek) | 返回一个值，指示集合中是否存在指定的星期几。 |

## 备注

对应于循环规则的 BYDAY 部分。

BYDAY 规则指定了用于月度或年度循环规则的星期几列表。

对于每个星期几，可以指定特定的第 N 次出现或全部出现。

从[`ByDay`](../recurrencerule/byday/)获取集合，并使用 `Add` 的其中一个重载向其添加项目。

## 示例

此示例将在每个月的最后一个星期五重复事件。

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Monthly;
rule.ByDay.Add(-1, DayOfWeek.Friday);
```

### 另请参见

* class [ByDay](../byday/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


