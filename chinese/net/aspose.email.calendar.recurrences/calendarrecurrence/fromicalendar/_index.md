---
title: "CalendarRecurrence.FromiCalendar"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarRecurrence 方法。从 iCalendar 重复模式创建一个 recurrence。"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar.recurrences/calendarrecurrence/fromicalendar/
---
## CalendarRecurrence.FromiCalendar method

从 iCalendar 重复模式创建一个重复。

```csharp
public static CalendarRecurrence FromiCalendar(string pattern)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | 字符串 | 要解析的 iCalendar 文本，可能包含 DTSTART、RRULE、EXRULE、RDATE 和 EXDATE 行。 |

### 返回值

文本描述的 [`CalendarRecurrence`](../)。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *pattern* 为 `null`。 |

## 备注

此方法的作用等同于 [`CalendarRecurrence`](../calendarrecurrence/)，在一次表达式中构建 recurrence 时更易阅读。

### 另请参见

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


