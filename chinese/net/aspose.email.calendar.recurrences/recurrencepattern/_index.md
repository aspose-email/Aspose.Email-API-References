---
title: "类 RecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.RecurrencePattern 类。表示事件重复的规则的循环模式"
type: docs
weight: 740
url: /zh/net/aspose.email.calendar.recurrences/recurrencepattern/
---
## RecurrencePattern class

表示重复模式：事件重复的规则。

```csharp
public abstract class RecurrencePattern
```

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
| [explicit operator](../../aspose.email.calendar.recurrences/recurrencepattern/op_explicit/) | 将 iCalendar 格式的循环规则字符串表示转换为 `RecurrencePattern`。 |

## 备注

此抽象类保存每个模式的设置——重复频率以及何时停止。不要直接实例化它；请使用匹配所需频率的派生类：

* [`DailyRecurrencePattern`](../dailyrecurrencepattern/) for an event that repeats every day or every few days.
* [`WeeklyRecurrencePattern`](../weeklyrecurrencepattern/) for an event that repeats on given days of the week.
* [`MonthlyRecurrencePattern`](../monthlyrecurrencepattern/) for an event that repeats on a day of the month.
* [`YearlyRecurrencePattern`](../yearlyrecurrencepattern/) for an event that repeats on a day of a given month.

模式可以在[`EndDate`](./enddate/)结束，或在[`Occurs`](./occurs/)次出现后结束；请仅设置其中一个，而不是两者同时设置。将模式分配给[`Recurrence`](../../aspose.email.calendar/appointment/recurrence/)可将单个事件转换为系列，其中[`StartDate`](../../aspose.email.calendar/appointment/startdate/)定义首次出现。

[`ToString`](./tostring/) renders the pattern as an iCalendar RRULE, and the explicit conversion from String parses one back.

## 示例

此示例将会议每隔两周重复一次，总计十次。

[C#]

```csharp
appointment.Recurrence = new WeeklyRecurrencePattern(10, 2);

// RRULE:FREQ=WEEKLY;COUNT=10;INTERVAL=2;WKST=MO
Console.WriteLine(appointment.Recurrence.ToString());
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


