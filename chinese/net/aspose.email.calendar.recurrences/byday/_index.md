---
title: "类 ByDay"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.ByDay 类。表示指定星期几的第 N 次出现或所有出现。"
type: docs
weight: 620
url: /zh/net/aspose.email.calendar.recurrences/byday/
---
## ByDay class

表示指定星期几的第 N 次出现（或所有出现）。

```csharp
public class ByDay
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ByDay](byday/#constructor_1)(DayOfWeek) | 初始化 `ByDay` 类的新实例，该实例表示指定星期几的所有出现。 |
| [ByDay](byday/#constructor)(int, DayOfWeek) | 初始化 `ByDay` 类的新实例，该实例表示指定的星期几的出现次数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DayOfWeek](../../aspose.email.calendar.recurrences/byday/dayofweek/) { get; set; } | 获取或设置星期几。 |
| [IsAllOccurrences](../../aspose.email.calendar.recurrences/byday/isalloccurrences/) { get; } | 获取一个值，指示此实例是否代表其星期几的每一次出现。 |
| [NthOccurrence](../../aspose.email.calendar.recurrences/byday/nthoccurrence/) { get; set; } | 获取或设置星期几的第 N 次出现。 |

## 备注

对应于在循环规则的 BYDAY 部分中指定的某一天。

可在月度或年度循环规则中使用，以指定指定星期几在一个月或一年中的第 N 次出现（或全部出现）。

BYDAY=MO 表示该月或该年的所有星期一。要表示全部出现，请将 [`NthOccurrence`](./nthoccurrence/) 设置为 0。

BYDAY=2MO 表示该月或该年的第二个星期一。

BYDAY=-1MO 表示该月或该年的最后一个星期一。

实例保存在 [`ByDayCollection`](../bydaycollection/) 中，这正是 [`ByDay`](../recurrencerule/byday/) 所公开的内容。

## 示例

[C#]

```csharp
// 每个星期一
var everyMonday = new ByDay(DayOfWeek.Monday);

// 该期间的第二个星期二
var secondTuesday = new ByDay(2, DayOfWeek.Tuesday);

// 该期间的最后一个星期五
var lastFriday = new ByDay(-1, DayOfWeek.Friday);
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


