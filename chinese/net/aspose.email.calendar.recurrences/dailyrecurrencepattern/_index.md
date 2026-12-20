---
title: "类 DailyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.DailyRecurrencePattern 类。表示一种每日重复类型的重复模式，即事件每天或每隔几天重复一次。"
type: docs
weight: 680
url: /zh/net/aspose.email.calendar.recurrences/dailyrecurrencepattern/
---
## DailyRecurrencePattern class

表示每日重复类型的重复模式：事件每天或每隔几天重复一次。

```csharp
public class DailyRecurrencePattern : RecurrencePattern
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_2)(DateTime) | 初始化 `DailyRecurrencePattern` 类的新实例，该实例在指定日期结束。 |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor)(int) | 初始化 `DailyRecurrencePattern` 类的新实例，该实例在指定次数后结束。 |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_3)(DateTime, int) | 使用指定的结束日期和间隔初始化 `DailyRecurrencePattern` 类的新实例。 |
| [DailyRecurrencePattern](dailyrecurrencepattern/#constructor_1)(int, int) | 使用指定的出现次数和间隔初始化 `DailyRecurrencePattern` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/recurrencepattern/enddate/) { get; set; } | 获取或设置重复结束的日期。 |
| [Interval](../../aspose.email.calendar.recurrences/recurrencepattern/interval/) { get; set; } | 获取或设置两次出现之间的重复单位数。 |
| [Occurs](../../aspose.email.calendar.recurrences/recurrencepattern/occurs/) { get; set; } | 获取或设置重复结束前的出现次数。 |
| [WeekStart](../../aspose.email.calendar.recurrences/recurrencepattern/weekstart/) { get; set; } | 获取或设置一周的起始日。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email.calendar.recurrences/recurrencepattern/tostring/)() | 返回表示当前对象的字符串。 |

## 备注

这是最简单的模式：[`Interval`](../recurrencepattern/interval/) 指定两次出现之间相隔多少天，模式可以在 [`EndDate`](../recurrencepattern/enddate/) 结束，或在出现 [`Occurs`](../recurrencepattern/occurs/) 次后结束。

对于仅在工作日发生的事件，请改用带有 WeekDay 的 [`WeeklyRecurrencePattern`](../weeklyrecurrencepattern/)。

## 示例

此示例将事件每隔三天重复一次，总计五次。

[C#]

```csharp
appointment.Recurrence = new DailyRecurrencePattern(5, 3);

// RRULE:FREQ=DAILY;COUNT=5;INTERVAL=3;WKST=MO
Console.WriteLine(appointment.Recurrence.ToString());
```

### 另请参见

* class [RecurrencePattern](../recurrencepattern/)
* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


