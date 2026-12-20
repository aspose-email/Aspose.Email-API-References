---
title: "枚举 CalendarMonth"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.CalendarMonth 枚举。表示年度重复所在的日历月份。"
type: docs
weight: 660
url: /zh/net/aspose.email.calendar.recurrences/calendarmonth/
---
## CalendarMonth enumeration

表示每年重复所在的日历月份。

```csharp
public enum CalendarMonth
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未设置月份。 |
| January | `1` | 一月。 |
| February | `2` | 二月。 |
| March | `3` | 三月。 |
| April | `4` | 四月。 |
| May | `5` | 五月。 |
| June | `6` | 六月。 |
| July | `7` | 七月。 |
| August | `8` | 八月。 |
| September | `9` | 九月。 |
| October | `10` | 十月。 |
| Novemeber | `11` | 十一月。 |
| December | `12` | 十二月。 |

## 备注

使用此枚举与[`StartMonth`](../yearlyrecurrencepattern/startmonth/)。数值与 iCalendar 中的月份编号相匹配，因此一月是 1，十二月是 12。

## 示例

此示例将在每年一月的第一天重复事件。

[C#]

```csharp
appointment.Recurrence = new YearlyRecurrencePattern(1, CalendarMonth.January);
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


