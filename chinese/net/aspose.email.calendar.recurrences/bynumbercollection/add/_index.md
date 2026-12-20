---
title: "ByNumberCollection.Add"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ByNumberCollection 方法。向集合中添加一个月、周、日、小时、分钟或秒。"
type: docs
weight: 10
url: /zh/net/aspose.email.calendar.recurrences/bynumbercollection/add/
---
## Add(int) {#add}

向集合中添加一个月、周、天、小时、分钟或秒。

```csharp
public int Add(int value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | Int32 | 要添加的值。 |

### 返回值

新添加项的零基索引。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | *value* 超出了此集合时间单位的有效范围。 |

## 备注

有效范围取决于集合的时间单位。若该单位允许，负值会从周期的末尾倒计数，因此 -1 表示其最后一天、月份或周。

### 另请参见

* class [ByNumberCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bynumbercollection/)
* assembly [Aspose.Email](../../../)

---

## Add(int[]) {#add_2}

一次性向集合中添加多个月、周、天、小时、分钟或秒。

```csharp
public void Add(int[] values)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | Int32[] | 要添加的值。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *values* 为 `null`。 |
| ArgumentOutOfRangeException | 其中一个值超出了此集合时间单位的有效范围。 |

## 备注

值按顺序添加，因此在调用失败时，违规值之前的值会被保留。

### 另请参见

* class [ByNumberCollection](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../bynumbercollection/)
* assembly [Aspose.Email](../../../)


