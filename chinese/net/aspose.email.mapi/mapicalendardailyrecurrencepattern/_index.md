---
title: "类 MapiCalendarDailyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarDailyRecurrencePattern 类。一个每 N 天或在选定星期几重复的循环。"
type: docs
weight: 16870
url: /zh/net/aspose.email.mapi/mapicalendardailyrecurrencepattern/
---
## MapiCalendarDailyRecurrencePattern class

每 N 天重复一次，或在每周的选定天重复的循环。

```csharp
public sealed class MapiCalendarDailyRecurrencePattern : MapiCalendarRecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendarDailyRecurrencePattern](mapicalendardailyrecurrencepattern/)() | 初始化 `MapiCalendarDailyRecurrencePattern` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | 获取或设置重复的日历系统。 |
| [DayOfWeek](../../aspose.email.mapi/mapicalendardailyrecurrencepattern/dayofweek/) { get; set; } | 获取或设置事件发生的星期几，用于在选定工作日的循环。 |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | 获取已删除或已更改的出现的原始日期。 |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | 获取或设置最后一次出现的日期，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterDate` 时使用。 |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | 获取或设置系列的结束方式。 |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | 获取系列的例外情况：详细信息已更改的出现。 |
| virtual [Frequency](../../aspose.email.mapi/mapicalendarrecurrencepattern/frequency/) { get; } | 获取系列重复的频率。 |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | 获取已更改的出现的日期。 |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | 获取或设置出现的次数，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterNOccurrences` 时使用。 |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | 获取或设置重复模式的类型。 |
| override [Period](../../aspose.email.mapi/mapicalendardailyrecurrencepattern/period/) { get; set; } | 获取或设置循环的间隔（天）。 |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | 获取或设置一个值，指示是否根据前一次的完成情况而非固定计划来计算下一个出现。用于循环任务。 |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | 获取或设置第一次出现的日期。 |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | 获取或设置一周的第一天。 |

## 备注

[`Period`](./period/) is the interval in days. To repeat on working days only, set [`DayOfWeek`](./dayofweek/) to the days of the week instead.

### 另请参见

* class [MapiCalendarRecurrencePattern](../mapicalendarrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


