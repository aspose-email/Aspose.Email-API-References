---
title: "类 MapiCalendarWeeklyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarWeeklyRecurrencePattern 类。每 N 周在选定的天重复，例如每两周的星期一和星期五。"
type: docs
weight: 17090
url: /zh/net/aspose.email.mapi/mapicalendarweeklyrecurrencepattern/
---
## MapiCalendarWeeklyRecurrencePattern class

每 N 周的选定天的循环，例如“每两周的星期一和星期五”。

```csharp
public sealed class MapiCalendarWeeklyRecurrencePattern : MapiCalendarRecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendarWeeklyRecurrencePattern](mapicalendarweeklyrecurrencepattern/)() | 初始化 `MapiCalendarWeeklyRecurrencePattern` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | 获取或设置重复的日历系统。 |
| [DayOfWeek](../../aspose.email.mapi/mapicalendarweeklyrecurrencepattern/dayofweek/) { get; set; } | 获取或设置事件发生的星期几。 |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | 获取已删除或已更改的出现的原始日期。 |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | 获取或设置最后一次出现的日期，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterDate` 时使用。 |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | 获取或设置系列的结束方式。 |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | 获取系列的例外情况：详细信息已更改的出现。 |
| virtual [Frequency](../../aspose.email.mapi/mapicalendarrecurrencepattern/frequency/) { get; } | 获取系列重复的频率。 |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | 获取已更改的出现的日期。 |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | 获取或设置出现的次数，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterNOccurrences` 时使用。 |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | 获取或设置重复模式的类型。 |
| override [Period](../../aspose.email.mapi/mapicalendarweeklyrecurrencepattern/period/) { get; set; } | 获取或设置重复的间隔（以周为单位）。 |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | 获取或设置一个值，指示是否根据前一次的完成情况而非固定计划来计算下一个出现。用于循环任务。 |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | 获取或设置第一次出现的日期。 |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | 获取或设置一周的第一天。 |

## 备注

[`Period`](./period/) is the interval in weeks and [`DayOfWeek`](./dayofweek/) the days.

### 另请参见

* class [MapiCalendarRecurrencePattern](../mapicalendarrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


