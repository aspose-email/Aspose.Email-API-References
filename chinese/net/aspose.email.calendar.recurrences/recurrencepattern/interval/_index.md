---
title: "RecurrencePattern.Interval"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrencePattern 属性。获取或设置两个出现之间的重复单位数"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar.recurrences/recurrencepattern/interval/
---
## RecurrencePattern.Interval property

获取或设置两次出现之间的重复单位数。

```csharp
public int Interval { get; set; }
```

### Property Value

间隔以模式频率的单位表示，例如每第二周为 2，或在未设置间隔时为 -1，日历将其读取为每个单位。

## 备注

单位取决于派生类：天对应 [`DailyRecurrencePattern`](../../dailyrecurrencepattern/)，周对应 [`WeeklyRecurrencePattern`](../../weeklyrecurrencepattern/)，依此类推。

### 另请参见

* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


