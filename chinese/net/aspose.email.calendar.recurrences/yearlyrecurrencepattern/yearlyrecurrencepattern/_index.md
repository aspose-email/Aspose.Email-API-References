---
title: "YearlyRecurrencePattern.YearlyRecurrencePattern"
second_title: "Aspose.Email 的 .NET API 参考"
description: "YearlyRecurrencePattern 构造函数。初始化一个未选择月份和日期的 YearlyRecurrencePattern 类的新实例。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar.recurrences/yearlyrecurrencepattern/yearlyrecurrencepattern/
---
## YearlyRecurrencePattern() {#constructor}

初始化一个未选择月份和日期的 [`YearlyRecurrencePattern`](../) 类的新实例。

```csharp
public YearlyRecurrencePattern()
```

## 备注

在新实例上设置 [`StartMonth`](../startmonth/)，然后选择 [`StartOffset`](../startoffset/) 或者 [`StartPosition`](../startposition/) 与 [`StartDay`](../startday/) 一起使用。

### 另请参见

* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## YearlyRecurrencePattern(int, CalendarMonth) {#constructor_2}

初始化一个按日期选择的天重复的 [`YearlyRecurrencePattern`](../) 类的新实例。

```csharp
public YearlyRecurrencePattern(int startOffset, CalendarMonth startMonth)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startOffset | Int32 | 月份中的天数，范围为 1 到 31，或 -1 到 -31，用于从月份末倒数。 |
| startMonth | CalendarMonth | 事件所在的月份。 |

### 另请参见

* enum [CalendarMonth](../../calendarmonth/)
* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)

---

## YearlyRecurrencePattern(CalendarDay, CalendarMonth, DayPosition) {#constructor_1}

初始化一个按月份位置选择的天重复的 [`YearlyRecurrencePattern`](../) 类的新实例。

```csharp
public YearlyRecurrencePattern(CalendarDay startDay, CalendarMonth startMonth, 
    DayPosition startPosition)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startDay | CalendarDay | 一周中的某天，或像 WeekDay 这样的天组。 |
| startMonth | CalendarMonth | 事件所在的月份。 |
| startPosition | DayPosition | 事件在该月份中的第几次出现的那一天。 |

### 另请参见

* enum [CalendarDay](../../calendarday/)
* enum [CalendarMonth](../../calendarmonth/)
* enum [DayPosition](../../dayposition/)
* class [YearlyRecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../yearlyrecurrencepattern/)
* assembly [Aspose.Email](../../../)


