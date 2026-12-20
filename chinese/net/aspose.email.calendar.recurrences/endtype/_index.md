---
title: "枚举 EndType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.Recurrences.EndType 枚举。指定重复规则的结束方式"
type: docs
weight: 710
url: /zh/net/aspose.email.calendar.recurrences/endtype/
---
## EndType enumeration

指定重复规则的结束方式。

```csharp
public enum EndType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 该模式没有结束时间，因此事件会无限重复。 |
| Until | `1` | 该模式在指定的结束日期结束，该日期是事件可能出现的最后一天。 |
| Count | `2` | 该模式在指定次数的出现后结束，计数包括第一次出现。 |

## 备注

规则可以无限运行、在某个日期停止，或在若干次出现后停止。两种有界形式互斥，正如 RFC 5545 中所定义的。

### 另请参见

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


