---
title: "Appointment.Recurrence"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件的重复模式，如果不重复则为 null"
type: docs
weight: 230
url: /zh/net/aspose.email.calendar/appointment/recurrence/
---
## Appointment.Recurrence property

获取或设置事件的重复模式，如果不重复则为 `null`。

```csharp
public RecurrencePattern Recurrence { get; set; }
```

### Property Value

一个描述事件如何重复的 [`RecurrencePattern`](../../../aspose.email.calendar.recurrences/recurrencepattern/)，单次出现时为 `null`。

## 备注

[`StartDate`](../startdate/) and [`EndDate`](../enddate/) define the first occurrence of the series; the pattern defines the ones that follow.

## 示例

此示例使事件每周重复，共十周。

[C#]

```csharp
// 每周重复一次，总计十次
appointment.Recurrence = new WeeklyRecurrencePattern(10, 1);
```

### 另请参见

* class [RecurrencePattern](../../../aspose.email.calendar.recurrences/recurrencepattern/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


