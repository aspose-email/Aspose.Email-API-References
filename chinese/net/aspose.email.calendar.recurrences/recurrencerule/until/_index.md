---
title: "RecurrenceRule.Until"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule 属性。获取或设置循环结束的日期"
type: docs
weight: 160
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/until/
---
## RecurrenceRule.Until property

获取或设置重复结束的日期。

```csharp
public DateTime Until { get; set; }
```

### Property Value

可能出现的最后日期；默认是 MaxValue。

## 备注

设置此属性还会将 [`EndType`](../endtype/) 设置为 Until。它会写入 iCalendar UNTIL 规则部分，该部分不能与 COUNT 同时出现，因此随后赋值 [`Count`](../count/) 会替代此结束方式。

### 另请参见

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


