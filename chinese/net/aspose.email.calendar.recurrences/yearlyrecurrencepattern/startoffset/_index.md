---
title: "YearlyRecurrencePattern.StartOffset"
second_title: "Aspose.Email 的 .NET API 参考"
description: "YearlyRecurrencePattern 属性。获取或设置事件发生的月份中的天数"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/startoffset/
---
## YearlyRecurrencePattern.StartOffset property

获取或设置事件发生的月份中的日期。

```csharp
public int StartOffset { get; set; }
```

### Property Value

月份中的日期，范围为 1 到 31，或 -1 到 -31（从月末倒数）；0 表示日期由 [`StartPosition`](../startposition/) 和 [`StartDay`](../startday/) 选择。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 分配的值小于 -31 或大于 31，或者已设置了 [`StartPosition`](../startposition/) 或 [`StartDay`](../startday/)。 |

## 备注

如果月份的天数少于所选的日期，则该月份没有对应的事件，例如 2 月 30 日永远不会产生事件。

### 另请参见

* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


