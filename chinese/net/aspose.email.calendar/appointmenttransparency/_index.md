---
title: "Enum AppointmentTransparency"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentTransparency enum. Defines whether an event blocks time in free/busy searches the iCalendar TRANSP property"
type: docs
weight: 560
url: /zh/net/aspose.email.calendar/appointmenttransparency/
---
## AppointmentTransparency enumeration

定义事件在空闲/忙碌搜索中是否阻塞时间（iCalendar TRANSP 属性）。

```csharp
public enum AppointmentTransparency
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `-1` | Transparency is not set. The calendar application will use its default behavior. |
| Transparent | `0` | The event does not block time and is shown as free. The period is available for scheduling. |
| Opaque | `2` | The event blocks time and is shown as busy. The period is not available for scheduling. |

## 备注

These values control how an event appears in free/busy searches and calendar availability calculations. Use the [`Transparency`](../appointment/transparency/) property to set the transparency of your appointments.

The TRANSP property is part of the iCalendar standard (RFC 5545) and affects how other users' calendar applications display your availability.

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Transparency = AppointmentTransparency.Opaque;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


