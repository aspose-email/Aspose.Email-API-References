---
title: "RecurrencePattern.op_Explicit"
second_title: "Aspose.Email 的 .NET API 参考"
description: "RecurrencePattern 方法。将 iCalendar 格式的循环规则的字符串表示转换为 RecurrencePattern。"
type: docs
weight: 60
url: /zh/net/aspose.email.calendar.recurrences/recurrencepattern/op_explicit/
---
## RecurrencePattern Explicit operator

将 iCalendar 格式的循环规则的字符串表示转换为 [`RecurrencePattern`](../)。

```csharp
public static explicit operator RecurrencePattern(string value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | 字符串 | 要解析的 iCalendar 循环规则，例如 "FREQ=DAILY;COUNT=10"。 |

### 返回值

规则描述的模式，如果 *value* 为 `null` 或为空则为 `null`。

## 备注

结果的类型取决于规则的频率，因此每周规则会产生一个 [`WeeklyRecurrencePattern`](../../weeklyrecurrencepattern/)。

## 示例

[C#]

```csharp
appointment.Recurrence = (RecurrencePattern)"FREQ=DAILY;COUNT=10";
```

### 另请参见

* class [RecurrencePattern](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../recurrencepattern/)
* assembly [Aspose.Email](../../../)


