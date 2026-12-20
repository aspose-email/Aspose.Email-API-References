---
title: "CalendarRecurrence.ExRules"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarRecurrence 属性。获取将出现从系列中取出的规则，即 iCalendar EXRULE 部分"
type: docs
weight: 60
url: /zh/net/aspose.email.calendar.recurrences/calendarrecurrence/exrules/
---
## CalendarRecurrence.ExRules property

获取将出现从系列中排除的规则（iCalendar EXRULE 部分）。

```csharp
public RecurrenceRuleCollection ExRules { get; }
```

### Property Value

一个 [`RecurrenceRuleCollection`](../../recurrencerulecollection/)，对于新建的重复规则它是空的。

## 备注

异常规则会从由 [`RRules`](../rrules/) 生成的日期中移除它生成的日期，这就是表达诸如“每月的第一天除外的每日”模式的方式。EXRULE 在 RFC 5545 中已被弃用，因此在已知日期时请使用 [`ExDates`](../exdates/)。

### 另请参见

* class [RecurrenceRuleCollection](../../recurrencerulecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


