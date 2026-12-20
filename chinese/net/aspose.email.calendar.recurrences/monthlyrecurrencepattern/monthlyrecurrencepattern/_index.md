---
title: "MonthlyRecurrencePattern.MonthlyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MonthlyRecurrencePattern 构造函数。初始化一个未选择日期的 MonthlyRecurrencePattern 类的新实例。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar.recurrences/monthlyrecurrencepattern/monthlyrecurrencepattern/
---
## MonthlyRecurrencePattern() {#constructor}

初始化一个未选择日期的 [`MonthlyRecurrencePattern`](../) 类的新实例。

```csharp
public MonthlyRecurrencePattern()
```

## 备注

在新实例上设置 [`StartOffset`](../startoffset/) 或者与 [`StartPosition`](../startposition/) 以及 [`StartDay`](../startday/) 一起使用，以指定事件在月份中的哪一天。

### 另请参见

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## MonthlyRecurrencePattern(int, int) {#constructor_2}

初始化一个由日期选择的日子重复的 [`MonthlyRecurrencePattern`](../) 类的新实例。

```csharp
public MonthlyRecurrencePattern(int startOffset, int interval)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startOffset | Int32 | 月份中的天数，范围为 1 到 31，或 -1 到 -31，用于从月份末倒数。 |
| 间隔 | Int32 | 两次出现之间的月份数。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *interval* 为负。 |

### 另请参见

* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## MonthlyRecurrencePattern(DayPosition, CalendarDay, int) {#constructor_1}

初始化一个新的 [`MonthlyRecurrencePattern`](../) 类实例，该实例在月份中按其位置选择的日期重复。

```csharp
public MonthlyRecurrencePattern(DayPosition startPosition, CalendarDay startDay, int interval)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startPosition | DayPosition | 事件在月份中该天的第几次出现。 |
| startDay | CalendarDay | 一周中的某天，或像 WeekDay 这样的天组。 |
| 间隔 | Int32 | 两次出现之间的月份数。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *interval* 为负。 |

### 另请参见

* enum [DayPosition](../../dayposition/)
* enum [CalendarDay](../../calendarday/)
* class [MonthlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../monthlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


