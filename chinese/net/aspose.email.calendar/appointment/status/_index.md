---
title: "Appointment.Status"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件的状态，例如暂定或已确认（iCalendar STATUS 属性）。新预约的默认值是 AppointmentStatus.Tentative。"
type: docs
weight: 280
url: /zh/net/aspose.email.calendar/appointment/status/
---
## Appointment.Status property

获取或设置事件的状态，例如暂定或已确认（iCalendar 的 STATUS 属性）。新预约的默认值是 `AppointmentStatus.Tentative`。

```csharp
public AppointmentStatus Status { get; set; }
```

### Property Value

一个描述事件本身状态的 [`AppointmentStatus`](../../appointmentstatus/) 值。

## 备注

[`CancelAppointment`](../cancelappointment/) sets the status to `AppointmentStatus.Cancelled` in the cancellation it produces, so there is no need to set it by hand when calling off a meeting.

### 另请参见

* enum [AppointmentStatus](../../appointmentstatus/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


