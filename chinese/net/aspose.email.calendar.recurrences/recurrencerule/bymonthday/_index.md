---
title: "RecurrenceRule.ByMonthDay"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule 属性。获取 iCalendar BYMONTHDAY 规则部分中出现所在的月份天数"
type: docs
weight: 60
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/bymonthday/
---
## RecurrenceRule.ByMonthDay property

获取事件发生的月份中的日期（iCalendar BYMONTHDAY 规则部分）。

```csharp
public ByNumberCollection ByMonthDay { get; }
```

### Property Value

一个 [`ByNumberCollection`](../../bynumbercollection/)，接受 1 到 31 的值，或 -1 到 -31 的值以从月末倒计数。

## 备注

如果给定月份不存在该天，则会被跳过，因此 31 在二月不会产生任何出现。

### 另请参见

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


