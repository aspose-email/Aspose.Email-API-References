---
title: "Aspose::Email::Calendar::Recurrences::RecurrenceRule 类"
linktitle: "RecurrenceRule"
articleTitle: "RecurrenceRule"
second_title: "Aspose.Email for C++"
description: "表示循环模式中的一次循环或例外规则。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.calendar.recurrences/recurrencerule/
---

## RecurrenceRule class

表示循环模式中的一次循环或例外规则。

对应 iCalendar 中的 RRULE 或 EXRULE 部分。

要构建重复规则，通常需要：

1. 在 Frequency 中指定规则的类型。

2. 使用 EndType、Count 或 Until 指定重复模式的结束方式。

3. 在一个或多个 ByXXX 集合中指定值。

注意，如果发现 ByXXX 规则部分的值超出可用范围（例如，二月的 BYMONTHDAY=30），则会被直接忽略。

规则中未包含但用于确定各个重复实例的开始时间和日期的信息取自 CalendarRecurrence::StartDate。例如，\"FREQ=YEARLY;BYMONTH=1\" 并未指定月份中的具体日期或时间。这些信息与 DTSTART 所指定的相同。

ByXXX 规则部分以某种方式修改重复。对于时间段等于或大于频率的 ByXXX 规则部分，通常会减少或限制生成的重复实例数量。例如，\"FREQ=DAILY;BYMONTH=1\" 将重复实例的数量从所有天数（如果未出现 BYMONTH 标记）减少到仅一月的所有天数。对于时间段小于频率的 ByXXX 规则部分，通常会增加或扩展重复的出现次数。例如，\"FREQ=YEARLY;BYMONTH=1,2\" 将年度重复集合中的天数从 1（如果未出现 BYMONTH 标记）增加到 2。

如果指定了多个 ByXXX 规则部分，则在评估指定的 Frequency 和 Interval 规则部分之后，按以下顺序将 ByXXX 规则部分应用于当前评估的出现集合：ByMonth、ByWeekNo、ByYearDay、ByMonthDay、ByDay、ByHour、ByMinute、BySecond 和 BySetPos；随后评估 Count 和 Until。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [RecurrenceRule](./recurrencerule/) | 初始化 RecurrenceRule 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Equals (2 overloads)](./equals/) | 确定指定的 RecurrenceRule 是否等于此实例。 |
| [FromiCalendar](./fromicalendar/) |  |
| [GenerateOccurrences](./generateoccurrences/) |  |
| [get_ByDay](./get_byday/) | 获取 ByDay。 |
| [get_ByHour](./get_byhour/) | 获取 ByHour。 |
| [get_ByMinute](./get_byminute/) | 获取 ByMinute。 |
| [get_ByMonth](./get_bymonth/) | 获取 ByMonth。 |
| [get_ByMonthDay](./get_bymonthday/) | 获取 ByMonthDay。 |
| [get_BySecond](./get_bysecond/) | 获取 BySecond。 |
| [get_BySetPos](./get_bysetpos/) | 获取 BySetPos。 |
| [get_ByWeekNo](./get_byweekno/) | 获取 ByWeekNo。 |
| [get_ByYearDay](./get_byyearday/) | 获取 ByYearDay。 |
| [get_Count](./get_count/) | 获取 Count。 |
| [get_EndType](./get_endtype/) | 获取结束类型。 |
| [get_Frequency](./get_frequency/) | 获取循环规则的类型。 |
| [get_FriendlyText](./get_friendlytext/) | 获取规则的用户友好文本。 |
| [get_Interval](./get_interval/) | 获取 Interval。 |
| [get_Until](./get_until/) | 获取 Until。 |
| [get_WeekStart](./get_weekstart/) | 获取一周的起始日。 |
| [GetDayOfWeekString](./getdayofweekstring/) |  |
| [GetHashCode](./gethashcode/) | GetHashCode 返回此对象的哈希函数。 |
| [IsValidByxxx](./isvalidbyxxx/) | 检查日期是否符合 BYxxx 条件。 |
| [set_Count](./set_count/) | 设置 Count。 |
| [set_EndType](./set_endtype/) | 设置结束类型。 |
| [set_Frequency](./set_frequency/) | 设置循环规则的类型。 |
| [set_Interval](./set_interval/) | 设置 Interval。 |
| [set_Until](./set_until/) | 设置 Until。 |
| [set_WeekStart](./set_weekstart/) | 设置一周的起始日。 |
| [ToiCalendar](./toicalendar/) |  |

