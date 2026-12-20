---
title: "RecurrenceRule.WeekStart"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule property. 获取或设置一周的起始日。"
type: docs
weight: 170
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/weekstart/
---
## RecurrenceRule.WeekStart property

获取或设置一周的起始日。

```csharp
public DayOfWeek WeekStart { get; set; }
```

### Property Value

一个 DayOfWeek 值；默认是 Monday。

## 备注

此值会写入 iCalendar WKST 规则部分。它对间隔大于一的每周规则以及 [`ByWeekNo`](../byweekno/) 都很重要，因为两者都从该日开始计算周数。

### 另请参见

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


