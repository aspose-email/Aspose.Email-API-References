---
title: "类 MapiCalendarMonthlyNthRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarMonthlyNthRecurrencePattern 类。每 N 个月的第 N 个工作日的重复，例如每月的第二个星期一"
type: docs
weight: 16920
url: /zh/net/aspose.email.mapi/mapicalendarmonthlynthrecurrencepattern/
---
## MapiCalendarMonthlyNthRecurrencePattern class

每 N 个月的第 N 个工作日的循环，例如“每月的第二个星期一”。

```csharp
public sealed class MapiCalendarMonthlyNthRecurrencePattern : 
    MapiCalendarYearlyAndMonthlyRecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendarMonthlyNthRecurrencePattern](mapicalendarmonthlynthrecurrencepattern/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | 获取或设置重复的日历系统。 |
| [Day](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/day/) { get; set; } | 获取或设置事件发生的月份日期。 |
| [DayOfWeek](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/dayofweek/) { get; set; } | 获取或设置事件发生的星期几，用于月份的第 N 个工作日的重复。 |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | 获取已删除或已更改的出现的原始日期。 |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | 获取或设置最后一次出现的日期，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterDate` 时使用。 |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | 获取或设置系列的结束方式。 |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | 获取系列的例外情况：详细信息已更改的出现。 |
| override [Frequency](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/frequency/) { get; } | 获取系列重复的频率：当 [`Period`](../mapicalendaryearlyandmonthlyrecurrencepattern/period/) 为 12 的倍数时为 `Yearly`，否则为 `Monthly`。 |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | 获取已更改的出现的日期。 |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | 获取或设置出现的次数，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterNOccurrences` 时使用。 |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | 获取或设置重复模式的类型。 |
| override [Period](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/period/) { get; set; } | 获取或设置重复的间隔（以月为单位）：12 表示每年一次的重复。 |
| [Position](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/position/) { get; set; } | 获取或设置事件在当月的 [`DayOfWeek`](../mapicalendaryearlyandmonthlyrecurrencepattern/dayofweek/) 第几次出现，例如第二次或最后一次。 |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | 获取或设置一个值，指示是否根据前一次的完成情况而非固定计划来计算下一个出现。用于循环任务。 |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | 获取或设置第一次出现的日期。 |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | 获取或设置一周的第一天。 |

## 备注

使用 [`DayOfWeek`](../mapicalendaryearlyandmonthlyrecurrencepattern/dayofweek/) 设置星期几，使用 [`Position`](../mapicalendaryearlyandmonthlyrecurrencepattern/position/) 设置其出现的次数，并使用 [`Period`](../mapicalendaryearlyandmonthlyrecurrencepattern/period/) 设置以月为单位的间隔。

### 另请参见

* class [MapiCalendarYearlyAndMonthlyRecurrencePattern](../mapicalendaryearlyandmonthlyrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


