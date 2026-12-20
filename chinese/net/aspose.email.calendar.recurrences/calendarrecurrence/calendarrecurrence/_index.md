---
title: "CalendarRecurrence.CalendarRecurrence"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarRecurrence 构造函数。初始化 CalendarRecurrence 类的一个新的空实例"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar.recurrences/calendarrecurrence/calendarrecurrence/
---
## CalendarRecurrence() {#constructor}

初始化一个新的、空的 [`CalendarRecurrence`](../) 类实例。

```csharp
public CalendarRecurrence()
```

## 备注

在生成出现之前，设置 [`StartDate`](../startdate/) 并向 [`RRules`](../rrules/) 添加至少一个规则。

### 另请参见

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## CalendarRecurrence(string) {#constructor_1}

从 iCalendar 重复模式初始化 [`CalendarRecurrence`](../) 类的一个新实例。

```csharp
public CalendarRecurrence(string pattern)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | 字符串 | 要解析的 iCalendar 文本，可能包含 DTSTART、RRULE、EXRULE、RDATE 和 EXDATE 行。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *pattern* 为 `null`。 |

## 示例

[C#]

```csharp
var recurrence = new CalendarRecurrence(
    "DTSTART:20261103T090000Z\r\nRRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=TU");
```

### 另请参见

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


