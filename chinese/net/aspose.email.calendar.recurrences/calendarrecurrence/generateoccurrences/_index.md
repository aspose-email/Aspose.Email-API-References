---
title: "CalendarRecurrence.GenerateOccurrences"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarRecurrence 方法。从其开始日期起生成系列的每一次出现"
type: docs
weight: 110
url: /zh/net/aspose.email.calendar.recurrences/calendarrecurrence/generateoccurrences/
---
## GenerateOccurrences() {#generateoccurrences}

生成系列的每一次出现，从其开始日期起。

```csharp
public DateCollection GenerateOccurrences()
```

### 返回值

一个按升序排列的 [`DateCollection`](../../datecollection/)，其中包含系列出现的日期。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) 未设置。 |

## 备注

永不结束的系列会产生无限数量的日期，因此生成将在公元 9000 年结束。使用 `GenerateOccurrences` 或 `GenerateOccurrences` 来请求较小的集合。

### 另请参见

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(int) {#generateoccurrences_1}

生成系列的首次出现，最多为请求的数量。

```csharp
public DateCollection GenerateOccurrences(int nNextOccurrences)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| nNextOccurrences | Int32 | 要生成的出现次数。 |

### 返回值

一个按升序排列的 [`DateCollection`](../../datecollection/)，最多包含 *nNextOccurrences* 个日期。如果系列提前结束，则返回的日期更少。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) 未设置。 |
| ArgumentOutOfRangeException | *nNextOccurrences* 小于或等于零。 |

## 备注

对永不结束的系列使用此重载，因为无法生成每一次出现。

### 另请参见

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime) {#generateoccurrences_2}

生成落在指定日期范围内的系列出现。

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rangeStart | DateTime | 要考虑的第一个日期。 |
| rangeEnd | DateTime | 要考虑的最后一个日期。 |

### 返回值

一个[`DateCollection`](../../datecollection/)，其中包含范围内的日期，按升序排列。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) 未设置。 |

## 备注

使用此重载来填充日历视图，仅请求屏幕上该期间的出现次数。

## 示例

[C#]

```csharp
DateCollection dates = recurrence.GenerateOccurrences(
    new DateTime(2026, 11, 1), new DateTime(2026, 11, 30));
```

### 另请参见

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## GenerateOccurrences(DateTime, DateTime, int) {#generateoccurrences_3}

生成落在指定日期范围内的系列出现，最多为请求的数量。

```csharp
public DateCollection GenerateOccurrences(DateTime rangeStart, DateTime rangeEnd, 
    int nNextOccurrences)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rangeStart | DateTime | 要考虑的第一个日期。 |
| rangeEnd | DateTime | 要考虑的最后一个日期。 |
| nNextOccurrences | Int32 | 要生成的出现次数。 |

### 返回值

一个[`DateCollection`](../../datecollection/)，其中包含范围内最多 *nNextOccurrences* 个日期，按升序排列。

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeException](../../../aspose.email/asposeexception/) | [`StartDate`](../startdate/) 未设置。 |
| ArgumentOutOfRangeException | *nNextOccurrences* 小于或等于零。 |

### 另请参见

* class [DateCollection](../../datecollection/)
* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


