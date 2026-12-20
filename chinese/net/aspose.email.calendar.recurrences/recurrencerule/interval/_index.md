---
title: "RecurrenceRule.Interval"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule 属性。获取或设置两次出现之间的频率单位数"
type: docs
weight: 150
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/interval/
---
## RecurrenceRule.Interval property

获取或设置两次出现之间的频率单位数。

```csharp
public int Interval { get; set; }
```

### Property Value

正数，例如在每周频率下每隔两周为 2；默认值为 1。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | 分配的值小于或等于零。 |

## 备注

间隔会写入 iCalendar INTERVAL 规则部分，并以 [`Frequency`](../frequency/) 提供的单位计数。

### 另请参见

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


