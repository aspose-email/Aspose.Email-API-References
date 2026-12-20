---
title: "类 MapiCalendarRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarRecurrencePattern 类。重复模式的基类，用于定义系列从何时开始、何时结束以及重复的频率。"
type: docs
weight: 16990
url: /zh/net/aspose.email.mapi/mapicalendarrecurrencepattern/
---
## MapiCalendarRecurrencePattern class

循环模式的基类：系列重复的频率、起始时间以及结束时间。

```csharp
public abstract class MapiCalendarRecurrencePattern
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CalendarType](../../aspose.email.mapi/mapicalendarrecurrencepattern/calendartype/) { get; set; } | 获取或设置重复的日历系统。 |
| [DeletedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/deletedinstancedates/) { get; } | 获取已删除或已更改的出现的原始日期。 |
| [EndDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/enddate/) { get; set; } | 获取或设置最后一次出现的日期，当 [`EndType`](./endtype/) 为 `EndAfterDate` 时使用。 |
| [EndType](../../aspose.email.mapi/mapicalendarrecurrencepattern/endtype/) { get; set; } | 获取或设置系列的结束方式。 |
| [Exceptions](../../aspose.email.mapi/mapicalendarrecurrencepattern/exceptions/) { get; } | 获取系列的例外情况：详细信息已更改的出现。 |
| virtual [Frequency](../../aspose.email.mapi/mapicalendarrecurrencepattern/frequency/) { get; } | 获取系列重复的频率。 |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | 获取已更改的出现的日期。 |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | 获取或设置出现次数，当 [`EndType`](./endtype/) 为 `EndAfterNOccurrences` 时使用。 |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | 获取或设置重复模式的类型。 |
| abstract [Period](../../aspose.email.mapi/mapicalendarrecurrencepattern/period/) { get; set; } | 获取或设置重复的间隔，以模式的单位（天、周或月）表示。 |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | 获取或设置一个值，指示是否根据前一次的完成情况而非固定计划来计算下一个出现。用于循环任务。 |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | 获取或设置第一次出现的日期。 |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | 获取或设置一周的第一天。 |

## 备注

使用以下派生类之一：[`MapiCalendarDailyRecurrencePattern`](../mapicalendardailyrecurrencepattern/)、[`MapiCalendarWeeklyRecurrencePattern`](../mapicalendarweeklyrecurrencepattern/)、[`MapiCalendarMonthlyRecurrencePattern`](../mapicalendarmonthlyrecurrencepattern/)、[`MapiCalendarMonthlyNthRecurrencePattern`](../mapicalendarmonthlynthrecurrencepattern/) 或 [`MapiCalendarYearlyAndMonthlyRecurrencePattern`](../mapicalendaryearlyandmonthlyrecurrencepattern/)，或者使用 [`MapiCalendarRecurrencePatternFactory`](../mapicalendarrecurrencepatternfactory/) 根据 iCalendar 规则创建模式。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


