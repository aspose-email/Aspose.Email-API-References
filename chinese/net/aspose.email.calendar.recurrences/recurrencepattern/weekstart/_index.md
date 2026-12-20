---
title: "RecurrencePattern.WeekStart"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrencePattern 属性。获取或设置一周的起始日。"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar.recurrences/recurrencepattern/weekstart/
---
## RecurrencePattern.WeekStart property

获取或设置一周的起始日。

```csharp
public CalendarDay WeekStart { get; set; }
```

### Property Value

一个 [`CalendarDay`](../../calendarday/) 值；默认是 Monday。

## 备注

此值会写入 iCalendar 的 WKST 属性。它会改变间隔大于一的每周模式产生的出现次数，因为要跳过的周是从这一天开始计数的。

### 另请参见

* enum [CalendarDay](../../calendarday/)
* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


