---
title: "枚举 DayPosition"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.DayPosition 枚举。指定在间隔内（通常在一个月内）重复出现的某一天的第几次出现。"
type: docs
weight: 700
url: /zh/net/aspose.email.calendar.recurrences/dayposition/
---
## DayPosition enumeration

指定在间隔内某一天的第几次出现，通常在一个月内。

```csharp
public enum DayPosition
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置位置。 |
| First | `1` | 在给定间隔中找到的第一次出现。 |
| Second | `2` | 在给定间隔中找到的第二次出现。 |
| Third | `3` | 在给定间隔中找到的第三次出现。 |
| Fourth | `4` | 在给定间隔中找到的第四次出现。 |
| Last | `5` | 在给定间隔中找到的最后一次出现。 |

## 备注

该位置从一周中在间隔内出现的多个日期中挑选出一次。与 [`CalendarDay`](../calendarday/) 配合使用，可表达诸如“本月的第二个星期二”或“本年的最后一个工作日”等模式。

将此枚举与 [`StartPosition`](../monthlyrecurrencepattern/startposition/) 和 [`StartPosition`](../yearlyrecurrencepattern/startposition/) 一起使用。

## 示例

此示例将在每个月的第二个星期二重复事件。

[C#]

```csharp
appointment.Recurrence = new MonthlyRecurrencePattern(
    DayPosition.Second, CalendarDay.Tuesday, 1);
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


