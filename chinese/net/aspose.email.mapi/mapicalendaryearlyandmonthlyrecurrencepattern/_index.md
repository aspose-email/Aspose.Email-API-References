---
title: "类 MapiCalendarYearlyAndMonthlyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarYearlyAndMonthlyRecurrencePattern 类。每 N 个月在指定的月份日期或月份的第 N 个工作日重复一次。周期为 12 的倍数时表示年度重复。"
type: docs
weight: 17100
url: /zh/net/aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/
---
## MapiCalendarYearlyAndMonthlyRecurrencePattern class

每 N 个月的循环：在当月的特定日期或当月的第 N 个工作日。周期为 12 的倍数时即为年度循环。

```csharp
public class MapiCalendarYearlyAndMonthlyRecurrencePattern : MapiCalendarRecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendarYearlyAndMonthlyRecurrencePattern](mapicalendaryearlyandmonthlyrecurrencepattern/)() | 初始化 `MapiCalendarYearlyAndMonthlyRecurrencePattern` 类的新实例。 |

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
| override [Frequency](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/frequency/) { get; } | 获取系列重复的频率：当 [`Period`](./period/) 为 12 的倍数时为 `Yearly`，否则为 `Monthly`。 |
| [ModifiedInstanceDates](../../aspose.email.mapi/mapicalendarrecurrencepattern/modifiedinstancedates/) { get; } | 获取已更改的出现的日期。 |
| [OccurrenceCount](../../aspose.email.mapi/mapicalendarrecurrencepattern/occurrencecount/) { get; set; } | 获取或设置出现的次数，当 [`EndType`](../mapicalendarrecurrencepattern/endtype/) 为 `EndAfterNOccurrences` 时使用。 |
| [PatternType](../../aspose.email.mapi/mapicalendarrecurrencepattern/patterntype/) { get; set; } | 获取或设置重复模式的类型。 |
| override [Period](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/period/) { get; set; } | 获取或设置重复的间隔（以月为单位）：12 表示每年一次的重复。 |
| [Position](../../aspose.email.mapi/mapicalendaryearlyandmonthlyrecurrencepattern/position/) { get; set; } | 获取或设置事件在月份中出现的 [`DayOfWeek`](./dayofweek/) 的哪一次，例如第二次或最后一次。 |
| [SlidingFlag](../../aspose.email.mapi/mapicalendarrecurrencepattern/slidingflag/) { get; set; } | 获取或设置一个值，指示是否根据前一次的完成情况而非固定计划来计算下一个出现。用于循环任务。 |
| [StartDate](../../aspose.email.mapi/mapicalendarrecurrencepattern/startdate/) { get; set; } | 获取或设置第一次出现的日期。 |
| [WeekStartDay](../../aspose.email.mapi/mapicalendarrecurrencepattern/weekstartday/) { get; set; } | 获取或设置一周的第一天。 |

## 备注

使用 [`Period`](./period/) 设置月份间隔：1 表示每月一次，12 表示每年一次。若要固定月份中的某一天，请设置 [`Day`](./day/)；例如，要设置最后一个星期五，请设置 [`DayOfWeek`](./dayofweek/) 和 [`Position`](./position/)。[`MapiCalendarMonthlyRecurrencePattern`](../mapicalendarmonthlyrecurrencepattern/) 和 [`MapiCalendarMonthlyNthRecurrencePattern`](../mapicalendarmonthlynthrecurrencepattern/) 是此类的特化形式。

## 示例

以下示例展示了如何为 MAPI 日历项创建年度重复模式。

[C#]

```csharp
// 创建一个 MapiCalendar
var calendar = new MapiCalendar(
    "Team Meeting",
    DateTime.Now,
    DateTime.Now.AddHours(2),
    " organizer@company.com",
    "attendee@company.com");

// 创建一个年度重复模式（每年 1 月 15 日重复）
var yearlyPattern = new MapiCalendarYearlyAndMonthlyRecurrencePattern()
{
    Period = 12,  // 12 months = 1 year
    Day = 15,     // 15th day of the month
    StartDate = DateTime.Now,
    EndDate = DateTime.Now.AddYears(5),
    Frequency = MapiCalendarRecurrenceFrequency.Yearly,
    PatternType = MapiCalendarRecurrencePatternType.Month,
    CalendarType = MapiCalendarRecurrenceCalendarType.CAL_GREGORIAN_US
};

// 设置重复模式
calendar.Recurrence = new MapiCalendarEventRecurrence()
{
    RecurrencePattern = yearlyPattern
};

// 保存日历项
calendar.Save("yearly_meeting.msg", SaveOptions.DefaultMsgUnicode);
```

[Visual Basic]

```csharp
' Create a MapiCalendar
Dim calendar As New MapiCalendar(
    "Team Meeting",
    DateTime.Now,
    DateTime.Now.AddHours(2),
    "organizer@company.com",
    "attendee@company.com")

' Create a yearly recurrence pattern (repeats every year on January 15th)
Dim yearlyPattern As New MapiCalendarYearlyAndMonthlyRecurrencePattern() With {
    .Period = 12,  ' 12 months = 1 year
    .Day = 15,     ' 15th day of the month
    .StartDate = DateTime.Now,
    .EndDate = DateTime.Now.AddYears(5),
    .Frequency = MapiCalendarRecurrenceFrequency.Yearly,
    .PatternType = MapiCalendarRecurrencePatternType.Month,
    .CalendarType = MapiCalendarRecurrenceCalendarType.CAL_GREGORIAN_US
}

' Set the recurrence pattern
calendar.Recurrence = New MapiCalendarEventRecurrence() With {
    .RecurrencePattern = yearlyPattern
}

' Save the calendar item
calendar.Save("yearly_meeting.msg", SaveOptions.DefaultMsgUnicode)
```

### 另请参见

* class [MapiCalendarRecurrencePattern](../mapicalendarrecurrencepattern/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


