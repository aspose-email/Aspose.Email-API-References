---
title: "类 MonthlyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.MonthlyRecurrencePattern 类。表示一种每月重复类型的重复模式，即在每月的某一天重复的事件。"
type: docs
weight: 730
url: /zh/net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/
---
## MonthlyRecurrencePattern class

表示每月重复类型的重复模式：在每月的某一天重复的事件。

```csharp
public class MonthlyRecurrencePattern : RecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor)() | 初始化 `MonthlyRecurrencePattern` 类的新实例，未选择任何日期。 |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor_2)(int, int) | 初始化 `MonthlyRecurrencePattern` 类的新实例，该实例按日期选择的某一天重复。 |
| [MonthlyRecurrencePattern](monthlyrecurrencepattern/#constructor_1)(DayPosition, CalendarDay, int) | 初始化 `MonthlyRecurrencePattern` 类的新实例，该实例按其在月份中的位置选择的某一天重复。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | 获取或设置重复结束的日期。 |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | 获取或设置两次出现之间的重复单位数。 |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | 获取或设置重复结束前的出现次数。 |
| [StartDay](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startday/) { get; set; } | 获取或设置事件发生的星期几。 |
| [StartOffset](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startoffset/) { get; set; } | 获取或设置事件发生的月份中的日期。 |
| [StartPosition](../../aspose.email.calendar.recurrences/monthlyrecurrencepattern/startposition/) { get; set; } | 获取或设置事件在月份中属于 [`StartDay`](./startday/) 的哪一次出现。 |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | 获取或设置一周的起始日。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | 返回表示当前对象的字符串。 |

## 备注

每月模式以两种方式之一选择日期，这两种方式互斥：

* By date, through [`StartOffset`](./startoffset/): the 15th of the month, or the 2nd from its end.
* By position, through [`StartPosition`](./startposition/) and [`StartDay`](./startday/): the second Tuesday, or the last working day.

[`Interval`](../recurrencepattern/interval/) says how many months lie between two occurrences, so an interval of three gives a quarterly event.

## 示例

此示例展示了两种选择日期的方式。

[C#]

```csharp
// 每月的第15天
appointment.Recurrence = new MonthlyRecurrencePattern(15, 1);

// 每三个月的最后一个星期五
appointment.Recurrence = new MonthlyRecurrencePattern(
    DayPosition.Last, CalendarDay.Friday, 3);
```

### 另请参见

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


