---
title: "Appointment.UniqueId"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取或设置事件的唯一标识符，即 iCalendar 的 UID 属性。在 Microsoft Exchange 中，它对应于 PidLidGlobalObjectId MAPI 属性。"
type: docs
weight: 310
url: /zh/net/aspose.email.calendar/appointment/uniqueid/
---
## Appointment.UniqueId property

获取或设置事件的唯一标识符（iCalendar 的 UID 属性）。在 Microsoft Exchange 中，它对应于 PidLidGlobalObjectId MAPI 属性。

```csharp
public string UniqueId { get; set; }
```

### Property Value

事件的全局唯一标识符。

## 备注

同一事件的所有副本共享此标识符，系统通过它将更新或取消与相应的事件匹配。重新发送事件时保持该标识符不变，并为新事件分配自己的标识符。

### 另请参见

* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


