---
title: "类 MapiCalendarAttendees"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiCalendarAttendees 类。会议的与会者及其响应的设置"
type: docs
weight: 16830
url: /zh/net/aspose.email.mapi/mapicalendarattendees/
---
## MapiCalendarAttendees class

会议的与会者及其响应设置。

```csharp
public sealed class MapiCalendarAttendees
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiCalendarAttendees](mapicalendarattendees/)() | 初始化 `MapiCalendarAttendees` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [AppointmentRecipients](../../aspose.email.mapi/mapicalendarattendees/appointmentrecipients/) { get; set; } | 获取或设置会议发送给的与会者。 |
| [AppointmentUnsendableRecipients](../../aspose.email.mapi/mapicalendarattendees/appointmentunsendablerecipients/) { get; set; } | 获取或设置会议无法发送给的与会者，例如已从会议中移除的与会者。 |
| [NotAllowPropose](../../aspose.email.mapi/mapicalendarattendees/notallowpropose/) { get; set; } | 获取或设置一个值，指示是否阻止与会者为会议提出新时间。 |
| [ResponseRequested](../../aspose.email.mapi/mapicalendarattendees/responserequested/) { get; set; } | 获取或设置一个值，指示组织者是否要求与会者作出响应。 |

## 备注

由 [`Attendees`](../mapicalendar/attendees/) 返回。[`AppointmentRecipients`](./appointmentrecipients/) 保存会议发送给的与会者；[`AppointmentUnsendableRecipients`](./appointmentunsendablerecipients/) 保存无法发送给的与会者，例如已移除的与会者。[`NotAllowPropose`](./notallowpropose/) 和 [`ResponseRequested`](./responserequested/) 控制与会者的响应方式。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


