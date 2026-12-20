---
title: "ByDayCollection.Add"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ByDayCollection 方法。向集合中添加一个 ByDay。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar.recurrences/bydaycollection/add/
---
## Add(ByDay) {#add}

向集合中添加一个 [`ByDay`](../../byday/)。

```csharp
public int Add(ByDay byDay)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| byDay | ByDay | 要添加到集合中的项。 |

### 返回值

新添加项的零基索引。

## 备注

此重载隐藏 Add，以返回新项的索引。

### 另请参见

* class [ByDay](../../byday/)
* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)

---

## Add(DayOfWeek) {#add_2}

创建一个 [`ByDay`](../../byday/)，它表示指定星期几的所有出现，并将其添加到集合中。

```csharp
public int Add(DayOfWeek dayOfWeek)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | 一周中的某一天。 |

### 返回值

新添加项的零基索引。

## 示例

[C#]

```csharp
// 期间的每个星期一和每个星期四
rule.ByDay.Add(DayOfWeek.Monday);
rule.ByDay.Add(DayOfWeek.Thursday);
```

### 另请参见

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)

---

## Add(int, DayOfWeek) {#add_1}

为指定的星期几出现次数创建一个 [`ByDay`](../../byday/)，并将其添加到集合中。

```csharp
public int Add(int nthOccurrence, DayOfWeek dayOfWeek)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| nthOccurrence | Int32 | 一周中该天的出现次数，范围为 -53 到 53；0 表示所有出现。 |
| dayOfWeek | DayOfWeek | 一周中的某一天。 |

### 返回值

新添加项的零基索引。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | *nthOccurrence* 小于 -53 或大于 53。 |

### 另请参见

* class [ByDayCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bydaycollection/)
* assembly [Aspose.Email](../../../)


