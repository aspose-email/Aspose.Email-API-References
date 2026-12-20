---
title: "Appointment.Flags"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件的标志，例如它是否持续整天。"
type: docs
weight: 110
url: /zh/net/aspose.email.calendar/appointment/flags/
---
## Appointment.Flags property

获取或设置事件的标志，例如它是否持续整天。

```csharp
public AppointmentFlags Flags { get; set; }
```

### Property Value

由 [`AppointmentFlags`](../../appointmentflags/) 值组合而成；默认是 `AppointmentFlags.None`。

## 示例

此示例将事件标记为整天事件。

[C#]

```csharp
appointment.Flags = AppointmentFlags.AllDayEvent;
```

### 另请参见

* enum [AppointmentFlags](../../appointmentflags/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


