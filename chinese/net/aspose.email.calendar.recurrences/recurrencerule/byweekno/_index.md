---
title: "RecurrenceRule.ByWeekNo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule 属性。获取出现所在的年份周数，对应 iCalendar BYWEEKNO 规则部分"
type: docs
weight: 90
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/byweekno/
---
## RecurrenceRule.ByWeekNo property

获取事件发生的年度周数（iCalendar BYWEEKNO 规则部分）。

```csharp
public ByNumberCollection ByWeekNo { get; }
```

### Property Value

一个 [`ByNumberCollection`](../../bynumbercollection/)，接受 1 到 53 的值，或 -1 到 -53 的值以从年末倒计。

## 备注

第一周取决于 [`WeekStart`](../weekstart/)。此规则部分仅在年度频率下有效。

### 另请参见

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


