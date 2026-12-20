---
title: "枚举 CalendarDay"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.CalendarDay enum. 表示重复发生的星期几"
type: docs
weight: 650
url: /zh/net/aspose.email.calendar.recurrences/calendarday/
---
## CalendarDay enumeration

表示重复发生的星期几。

```csharp
public enum CalendarDay
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置日期。 |
| Monday | `1` | 星期一。 |
| Tuesday | `2` | 星期二。 |
| Wednesday | `3` | 星期三。 |
| Thursday | `4` | 星期四。 |
| Friday | `5` | 星期五。 |
| Saturday | `6` | 星期六。 |
| Sunday | `7` | 星期日。 |
| Day | `8` | 表示一周的所有天：SU,MO,TU,WE,TH,FR,SA。 |
| WeekDay | `9` | 表示工作日：MO,TU,WE,TH,FR。 |
| WeekendDay | `10` | 表示周末的天数：SU,SA。 |

## 备注

除了七个工作日之外，该枚举还有三个集合值——Day、WeekDay 和 WeekendDay——它们代表一组天而不是单个天。正是它们使得类似“本月最后一个工作日”这样的模式成为可能。

在以下位置使用此枚举：[`StartDays`](../weeklyrecurrencepattern/startdays/)、[`StartDay`](../monthlyrecurrencepattern/startday/)、[`StartDay`](../yearlyrecurrencepattern/startday/) 和 [`WeekStart`](../recurrencepattern/weekstart/)。

## 示例

此示例在四周内将事件重复在每个工作日。

[C#]

```csharp
var pattern = new WeeklyRecurrencePattern(4);
pattern.StartDays = new[] { CalendarDay.WeekDay };
appointment.Recurrence = pattern;
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


