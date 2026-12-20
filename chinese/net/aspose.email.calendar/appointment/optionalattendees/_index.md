---
title: "Appointment.OptionalAttendees"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取事件的可选与会者（具有 ROLEOPTPARTICIPANT 角色）"
type: docs
weight: 200
url: /zh/net/aspose.email.calendar/appointment/optionalattendees/
---
## Appointment.OptionalAttendees property

获取事件的可选与会者（ROLE=OPT-PARTICIPANT 的与会者）。

```csharp
public MailAddressCollection OptionalAttendees { get; }
```

### Property Value

一个 [`MailAddressCollection`](../../../aspose.email/mailaddresscollection/)，其中包含受欢迎但非必需出席的参与者。

## 备注

该集合作为属性是只读的，但其内容可以更改，因此可选与会者应添加到此处返回的集合中，而不是通过分配新集合。

### 另请参见

* class [MailAddressCollection](../../../aspose.email/mailaddresscollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


