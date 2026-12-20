---
title: "类 YearlyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.YearlyRecurrencePattern 类。表示一种年度循环模式，即在给定月份的某一天重复的事件"
type: docs
weight: 780
url: /zh/net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/
---
## YearlyRecurrencePattern class

表示每年重复类型的重复模式：在指定月份的某一天重复的事件。

```csharp
public class YearlyRecurrencePattern : RecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor)() | 初始化一个未选择月份和日期的 `YearlyRecurrencePattern` 类的新实例。 |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor_2)(int, CalendarMonth) | 初始化一个 `YearlyRecurrencePattern` 类的新实例，该实例按日期选择的某一天重复。 |
| [YearlyRecurrencePattern](yearlyrecurrencepattern/#constructor_1)(CalendarDay, CalendarMonth, DayPosition) | 初始化一个 `YearlyRecurrencePattern` 类的新实例，该实例按其在月份中的位置选择的某一天重复。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | 获取或设置重复结束的日期。 |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | 获取或设置两次出现之间的重复单位数。 |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | 获取或设置重复结束前的出现次数。 |
| [StartDay](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startday/) { get; set; } | 获取或设置事件发生的星期几。 |
| [StartMonth](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startmonth/) { get; set; } | 获取或设置事件所在的月份。 |
| [StartOffset](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startoffset/) { get; set; } | 获取或设置事件发生的月份中的日期。 |
| [StartPosition](../../aspose.email.calendar.recurrences/yearlyrecurrencepattern/startposition/) { get; set; } | 获取或设置事件在月份中属于 [`StartDay`](./startday/) 的哪一次出现。 |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | 获取或设置一周的起始日。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | 返回表示当前对象的字符串。 |

## 备注

[`StartMonth`](./startmonth/) says which month the event falls in, and the day within that month is picked in one of two mutually exclusive ways:

* By date, through [`StartOffset`](./startoffset/): the 1st of January, or the 2nd day from the end of December.
* By position, through [`StartPosition`](./startposition/) and [`StartDay`](./startday/): the last Thursday of November.

此模式适用于纪念日和公共假日，包括固定日期的以及落在特定星期几的假日。

## 示例

此示例展示了两种选择日期的方式。

[C#]

```csharp
// 每年 1 月 1 日
appointment.Recurrence = new YearlyRecurrencePattern(1, CalendarMonth.January);

// 每年十一月的最后一个星期四
appointment.Recurrence = new YearlyRecurrencePattern(
    CalendarDay.Thursday, CalendarMonth.Novemeber, DayPosition.Last);
```

### 另请参见

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


