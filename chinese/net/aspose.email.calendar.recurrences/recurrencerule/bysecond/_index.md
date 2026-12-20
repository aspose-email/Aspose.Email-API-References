---
title: "RecurrenceRule.BySecond"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule 属性。获取 iCalendar BYSECOND 规则部分中出现所在的分钟内的秒数"
type: docs
weight: 70
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/bysecond/
---
## RecurrenceRule.BySecond property

获取事件发生的秒数（iCalendar BYSECOND 规则部分）。

```csharp
public ByNumberCollection BySecond { get; }
```

### Property Value

一个 [`ByNumberCollection`](../../bynumbercollection/)，接受 0 到 59 的值。

## 备注

向频率粗于秒的规则添加秒会扩大出现集合，因此列出两秒的每日规则会产生每天两次出现。

### 另请参见

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


