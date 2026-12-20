---
title: "MonthlyRecurrencePattern.StartOffset"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MonthlyRecurrencePattern 属性。获取或设置事件所在月份的日期。"
type: docs
weight: 30
url: /zh/net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/startoffset/
---
## MonthlyRecurrencePattern.StartOffset property

获取或设置事件发生的月份中的日期。

```csharp
public int StartOffset { get; set; }
```

### Property Value

月份中的日期，范围为 1 到 31，或 -1 到 -31（从月末倒数）；0 表示日期由 [`StartPosition`](../startposition/) 和 [`StartDay`](../startday/) 选择。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 分配的值小于 -31 或大于 31。 |

## 备注

如果月份的天数少于所选的日期，则该日期没有出现，因此 31 号仅在一年中的七个月产生事件。使用 -1 表示每月的最后一天。

### 另请参见

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


