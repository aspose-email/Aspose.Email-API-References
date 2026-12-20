---
title: "RecurrenceRule.BySetPos"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrenceRule property. 获取在出现集合中的位置，由其他规则部分生成 iCalendar BYSETPOS 规则部分。"
type: docs
weight: 80
url: /zh/net/aspose.email.calendar.recurrences/recurrencerule/bysetpos/
---
## RecurrenceRule.BySetPos property

获取其他规则部分产生的出现集合中的位置（iCalendar BYSETPOS 规则部分）。

```csharp
public ByNumberCollection BySetPos { get; }
```

### Property Value

一个 [`ByNumberCollection`](../../bynumbercollection/)，接受从 1 到 366 的值，或从 -1 到 -366 的值以从集合末尾倒计数。

## 备注

此规则部分最后应用，在所有其他 ByXXX 部分之后，这正是实现诸如 "本月倒数第二个工作日" 模式的原因。

### 另请参见

* class [ByNumberCollection](../../bynumbercollection/)
* class [RecurrenceRule](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencerule/)
* assembly [Aspose.Email](../../../)


