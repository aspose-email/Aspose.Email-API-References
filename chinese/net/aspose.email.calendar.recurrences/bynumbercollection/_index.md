---
title: "类 ByNumberCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.ByNumberCollection 类。表示循环规则中月份、周、天、小时、分钟或秒的集合"
type: docs
weight: 640
url: /zh/net/aspose.email.calendar.recurrences/bynumbercollection/
---
## ByNumberCollection class

表示在重复规则中一组月份、周、天、小时、分钟或秒。

```csharp
public class ByNumberCollection : List<int>
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.calendar.recurrences/bynumbercollection/add/#add)(int) | 向集合中添加一个月、周、天、小时、分钟或秒。 |
| [Add](../../aspose.email.calendar.recurrences/bynumbercollection/add/#add_2)(int[]) | 一次性向集合中添加多个月、周、天、小时、分钟或秒。 |

## 备注

对应于循环规则中的各种 BYXXX 部分，如 BYMONTH 或 BYMONTHDAY。

大多数 [`RecurrenceRule`](../recurrencerule/) 的 ByXXX 属性实现为 ByNumberCollection。

每个实例都了解其时间单位允许的范围，并拒绝超出范围的值，因此月份集合接受 1 到 12，而分钟集合接受 0 到 59。该集合不能直接创建；请从所需的 [`RecurrenceRule`](../recurrencerule/) 的属性中获取。

## 示例

此示例在一月和七月的第 1 天和第 15 天重复事件。

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Yearly;
rule.ByMonth.Add(new[] { 1, 7 });
rule.ByMonthDay.Add(new[] { 1, 15 });
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


