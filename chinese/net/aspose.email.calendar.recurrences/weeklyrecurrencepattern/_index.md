---
title: "类 WeeklyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.WeeklyRecurrencePattern 类。表示一种每周循环类型的重复模式，即在指定的星期几重复的事件。"
type: docs
weight: 770
url: /zh/net/aspose.email.calendar.recurrences/weeklyrecurrencepattern/
---
## WeeklyRecurrencePattern class

表示每周重复类型的重复模式：在指定的星期几重复的事件。

```csharp
public class WeeklyRecurrencePattern : RecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_2)(DateTime) | 初始化 `WeeklyRecurrencePattern` 类的新实例，该实例在指定日期结束。 |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor)(int) | 初始化 `WeeklyRecurrencePattern` 类的新实例，该实例在指定次数的出现后结束。 |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_3)(DateTime, int) | 使用指定的结束日期和间隔初始化 `WeeklyRecurrencePattern` 类的新实例。 |
| [WeeklyRecurrencePattern](weeklyrecurrencepattern/#constructor_1)(int, int) | 使用指定的出现次数和间隔初始化 `WeeklyRecurrencePattern` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | 获取或设置重复结束的日期。 |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | 获取或设置两次出现之间的重复单位数。 |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | 获取或设置重复结束前的出现次数。 |
| [StartDays](../../aspose.email.calendar.recurrences/weeklyrecurrencepattern/startdays/) { get; set; } | 获取或设置事件发生的星期几。 |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | 获取或设置一周的起始日。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | 返回表示当前对象的字符串。 |

## 备注

将 [`StartDays`](./startdays/) 设置为事件发生的日期，将 [`Interval`](../recurrencepattern/interval/) 设置为两次重复之间的周数。当 [`StartDays`](./startdays/) 未设置时，事件将在其首次出现的星期几重复。

[`CalendarDay`](../calendarday/) 的集合值，例如 WeekDay，代表一整组天数，从而覆盖事件在每个工作日发生的常见情况。

## 示例

此示例将在八周内每周一和周四重复会议。

[C#]

```csharp
var pattern = new WeeklyRecurrencePattern(8);
pattern.StartDays = new[] { CalendarDay.Monday, CalendarDay.Thursday };
appointment.Recurrence = pattern;
```

### 另请参见

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


