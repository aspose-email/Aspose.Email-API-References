---
title: "RecurrenceRule.Count"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule property. 获取或设置在此之后递归结束的出现次数。"
type: docs
weight: 110
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/count/
---
## RecurrenceRule.Count property

获取或设置重复结束前的出现次数。

```csharp
public int Count { get; set; }
```

### Property Value

一个正数的出现次数，包括第一次。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | 分配的值小于或等于零。 |

## 备注

设置此属性还会将 [`EndType`](../endtype/) 设置为 Count。它会写入 iCalendar COUNT 规则部分，该部分不能与 UNTIL 同时出现，因此随后分配 [`Until`](../until/) 会替代此结束规则的方式。

### 另请参见

* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


