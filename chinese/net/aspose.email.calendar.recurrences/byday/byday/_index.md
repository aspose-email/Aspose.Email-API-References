---
title: "ByDay.ByDay"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ByDay 构造函数。初始化 ByDay 类的新实例，该实例表示指定星期的所有出现。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar.recurrences/byday/byday/
---
## ByDay(DayOfWeek) {#constructor_1}

初始化 [`ByDay`](../) 类的新实例，该实例表示指定星期的所有出现。

```csharp
public ByDay(DayOfWeek dayOfWeek)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| dayOfWeek | DayOfWeek | 一周中的某一天。 |

## 备注

[`NthOccurrence`](../nthoccurrence/) is set to 0, so every such day in the period matches.

### 另请参见

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)

---

## ByDay(int, DayOfWeek) {#constructor}

初始化 [`ByDay`](../) 类的新实例，该实例表示一周中某天的指定出现次数。

```csharp
public ByDay(int nthOccurrence, DayOfWeek dayOfWeek)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| nthOccurrence | Int32 | 一周中该天的出现次数，范围为 -53 到 53；0 表示所有出现。 |
| dayOfWeek | DayOfWeek | 一周中的某一天。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | *nthOccurrence* 小于 -53 或大于 53。 |

### 另请参见

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)


