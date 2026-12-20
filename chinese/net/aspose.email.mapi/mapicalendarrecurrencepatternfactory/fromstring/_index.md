---
title: "MapiCalendarRecurrencePatternFactory.FromString"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiCalendarRecurrencePatternFactory 方法。从 iCalendar 循环规则创建一个重复模式"
type: docs
weight: 10
url: /zh/net/aspose.email.mapi/mapicalendarrecurrencepatternfactory/fromstring/
---
## MapiCalendarRecurrencePatternFactory.FromString method

根据 iCalendar 重复规则创建重复模式。

```csharp
public static MapiCalendarRecurrencePattern FromString(string pattern)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 模式 | 字符串 | iCalendar 格式的规则：一行 `DTSTART`，随后是一行 `RRULE`，可选地还有 `EXDATE` 行，例如 `DTSTART:20261102T100000Z` 和 `RRULE:FREQ=WEEKLY;BYDAY=MO;COUNT=10`。 |

### 返回值

第一个 `RRULE` 的模式，将 `EXDATE` 日期添加到其已删除的出现中；如果 *pattern* 为 `null` 或没有 `RRULE`，则为 `null`。

### 另请参见

* class [MapiCalendarRecurrencePattern](../../mapicalendarrecurrencepattern/)
* class [MapiCalendarRecurrencePatternFactory](../)
* namespace [Aspose.Email.Mapi](../../mapicalendarrecurrencepatternfactory/)
* assembly [Aspose.Email](../../../)


