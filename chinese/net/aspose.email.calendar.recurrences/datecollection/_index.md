---
title: "类 DateCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.DateCollection 类。表示 DateTime 值的集合"
type: docs
weight: 690
url: /zh/net/aspose.email.calendar.recurrences/datecollection/
---
## DateCollection class

表示 DateTime 值的集合。

```csharp
public class DateCollection : List<DateTime>
```

## 备注

对应于循环模式的 RDATE 和 EXDATE 部分，这些部分列出单个日期而不是描述规则。[`RDates`](../calendarrecurrence/rdates/) 保存要添加到系列的日期，[`ExDates`](../calendarrecurrence/exdates/) 保存要排除的日期。

它派生自 List，因此所有列表操作如 `Add`、`Remove`、`Count` 和索引均可使用。集合不能直接创建；请从所需的[`CalendarRecurrence`](../calendarrecurrence/)属性中获取它。

## 示例

此示例在每日系列中排除一个日期。

[C#]

```csharp
var recurrence = new CalendarRecurrence();
var rule = recurrence.RRules.Add();
rule.Frequency = Frequency.Daily;
recurrence.ExDates.Add(new DateTime(2026, 11, 3));
```

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


