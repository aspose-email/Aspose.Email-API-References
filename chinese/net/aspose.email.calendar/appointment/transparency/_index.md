---
title: "Appointment.Transparency"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件在空闲/忙碌查询中是否阻塞时间，即 iCalendar 的 TRANSP 属性。新约会的默认值是 AppointmentTransparency.Opaque。"
type: docs
weight: 300
url: /zh/net/aspose.email.calendar/appointment/transparency/
---
## Appointment.Transparency property

获取或设置事件在空闲/忙碌查询中是否阻塞时间（iCalendar 的 TRANSP 属性）。新预约的默认值是 `AppointmentTransparency.Opaque`。

```csharp
public AppointmentTransparency Transparency { get; set; }
```

### Property Value

`AppointmentTransparency.Opaque` 表示占用时间，或 `AppointmentTransparency.Transparent` 表示保持可用。

## 备注

这是 iCalendar 显示可用性的标准方式。Microsoft Outlook 和 Exchange 使用 [`MicrosoftBusyStatus`](../microsoftbusystatus/) 替代，它进一步区分了如暂定和外出等状态。

### 另请参见

* enum [AppointmentTransparency](../../appointmenttransparency/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


