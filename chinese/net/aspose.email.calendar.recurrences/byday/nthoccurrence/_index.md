---
title: "ByDay.NthOccurrence"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ByDay 属性。获取或设置一周中第 nth 次出现。"
type: docs
weight: 40
url: /zh/net/aspose.email.calendar.recurrences/byday/nthoccurrence/
---
## ByDay.NthOccurrence property

获取或设置星期几的第 N 次出现。

```csharp
public int NthOccurrence { get; set; }
```

### Property Value

一周中该天的出现次数，范围为 -53 到 53；0 表示所有出现。

### 异常

| 异常 | 条件 |
| --- | --- |
| InvalidOperationException | 赋值小于 -53 或大于 53。 |

## 备注

此属性的有效范围是 -53 到 53。

正值表示从周期开始的第 N 次出现，例如 NthOccurrence = 1 表示该周中第 1 次出现。

负值表示从周期结束的第 N 次出现，例如 NthOccurrence = -1 表示该周中最后一次出现。

当 NthOccurrence 为 0 时，表示指定星期的所有出现。例如，BYDAY=MO 的 NthOccurrence 为 0，表示集合中的所有星期一。

### 另请参见

* class [ByDay](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../byday/)
* assembly [Aspose.Email](../../../)


