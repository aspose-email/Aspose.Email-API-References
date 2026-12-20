---
title: "类 CalendarRecurrence"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.CalendarRecurrence 类。表示完整的 iCalendar 循环，包括规则和各个日期，这些共同定义了一系列事件发生的时间。"
type: docs
weight: 670
url: /zh/net/aspose.email.calendar.recurrences/calendarrecurrence/
---
## CalendarRecurrence class

表示完整的 iCalendar 重复：规则以及共同定义一系列事件发生时间的各个日期。

```csharp
public class CalendarRecurrence : IEquatable<CalendarRecurrence>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [CalendarRecurrence](calendarrecurrence/#constructor)() | 初始化 `CalendarRecurrence` 类的一个新的空实例。 |
| [CalendarRecurrence](calendarrecurrence/#constructor_1)(string) | 从 iCalendar 重复模式初始化 `CalendarRecurrence` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndDate](../../aspose.email.calendar.recurrences/calendarrecurrence/enddate/) { get; set; } | 获取或设置第一次出现结束的日期。 |
| [ExDates](../../aspose.email.calendar.recurrences/calendarrecurrence/exdates/) { get; } | 获取系列中排除的单个日期（iCalendar EXDATE 部分）。 |
| [ExRules](../../aspose.email.calendar.recurrences/calendarrecurrence/exrules/) { get; } | 获取将出现从系列中排除的规则（iCalendar EXRULE 部分）。 |
| [RDates](../../aspose.email.calendar.recurrences/calendarrecurrence/rdates/) { get; } | 获取添加到系列中的单个日期（iCalendar RDATE 部分）。 |
| [RRules](../../aspose.email.calendar.recurrences/calendarrecurrence/rrules/) { get; } | 获取生成系列中出现的规则（iCalendar RRULE 部分）。 |
| [StartDate](../../aspose.email.calendar.recurrences/calendarrecurrence/startdate/) { get; set; } | 获取或设置系列开始的日期。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromiCalendar](../../aspose.email.calendar.recurrences/calendarrecurrence/fromicalendar/)(string) | 从 iCalendar 重复模式创建一个重复。 |
| static [FromRecurrence](../../aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/#fromrecurrence)(string) | 从 Microsoft Exchange Web Services 使用的 XML 重复模式创建一个重复。 |
| static [FromRecurrence](../../aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/#fromrecurrence_1)(XmlElement) | 从包含 Microsoft Exchange Web Services 使用的 XML 重复模式的 XmlElement 创建一个重复。 |
| virtual [Equals](../../aspose.email.calendar.recurrences/calendarrecurrence/equals/#equals)(CalendarRecurrence) | 确定指定的 `CalendarRecurrence` 是否等于此实例。 |
| override [Equals](../../aspose.email.calendar.recurrences/calendarrecurrence/equals/#equals_1)(object) | 确定指定的对象是否等于当前对象。 |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences)() | 生成系列的每一次出现，从其开始日期起。 |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_1)(int) | 生成系列的首次出现，最多为请求的数量。 |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_2)(DateTime, DateTime) | 生成落在指定日期范围内的系列出现。 |
| [GenerateOccurrences](../../aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/#generateoccurrences_3)(DateTime, DateTime, int) | 生成落在指定日期范围内的系列出现，最多为请求的数量。 |
| override [GetHashCode](../../aspose.email.calendar.recurrences/calendarrecurrence/gethashcode/)() | 返回此实例的哈希码。 |
| [ToiCalendar](../../aspose.email.calendar.recurrences/calendarrecurrence/toicalendar/)() | 返回 iCalendar 文本形式的重复。 |
| [operator ==](../../aspose.email.calendar.recurrences/calendarrecurrence/op_equality/) | 确定两个重复是否相等。 |
| [operator !=](../../aspose.email.calendar.recurrences/calendarrecurrence/op_inequality/) | 确定两个重复是否不相等。 |

## 备注

一个重复由四个部分组成，每个部分可能包含多个条目：

* [`RRules`](./rrules/) — the rules that generate the occurrences (the iCalendar RRULE parts).
* [`ExRules`](./exrules/) — the rules that take occurrences out again (EXRULE).
* [`RDates`](./rdates/) — single dates added to the series (RDATE).
* [`ExDates`](./exdates/) — single dates left out of the series (EXDATE).

[`StartDate`](./startdate/) is the date the series starts from and must be set before any occurrence can be worked out. Call one of the `GenerateOccurrences` overloads to get the dates the series falls on, and [`ToiCalendar`](./toicalendar/) to write the recurrence back as iCalendar text.

此类完整地建模了一个重复，这使其比 [`RecurrencePattern`](../recurrencepattern/) 系列（由 [`Recurrence`](../../aspose.email.calendar/appointment/recurrence/) 使用）更强大且更冗长。

## 示例

此示例列出了每隔第二个星期二举行的事件的前五次出现。

[C#]

```csharp
var recurrence = new CalendarRecurrence();
recurrence.StartDate = new DateTime(2026, 11, 3);

var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Weekly;
rule.Interval = 2;
rule.ByDay.Add(DayOfWeek.Tuesday);

foreach (DateTime date in recurrence.GenerateOccurrences(5))
{
    Console.WriteLine(date.ToShortDateString());
}
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


