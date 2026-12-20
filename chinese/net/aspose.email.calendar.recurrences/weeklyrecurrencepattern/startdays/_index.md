---
title: "WeeklyRecurrencePattern.StartDays"
second_title: "Aspose.Email 的 .NET API 参考"
description: "WeeklyRecurrencePattern 属性。获取或设置事件发生的星期几"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar.recurrences/weeklyrecurrencepattern/startdays/
---
## WeeklyRecurrencePattern.StartDays property

获取或设置事件发生的星期几。

```csharp
public CalendarDay[] StartDays { get; set; }
```

### Property Value

一个包含 [`CalendarDay`](../../calendarday/) 值的数组，或 `null` 表示在首次出现的星期几上重复。

## 备注

这些天会写入 iCalendar 的 BYDAY 属性。像 WeekDay 这样的集合值会替换数组的其余部分，因为它已经代表一组天。

### 另请参见

* enum [CalendarDay](../../calendarday/)
* class [WeeklyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../weeklyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


