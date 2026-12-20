---
title: "枚举 AppointmentStatus"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentStatus 枚举。定义事件的整体确认状态，即 iCalendar 的 STATUS 属性。"
type: docs
weight: 550
url: /zh/net/aspose.email.calendar/appointmentstatus/
---
## AppointmentStatus enumeration

定义事件的整体确认状态（iCalendar STATUS 属性）。

```csharp
public enum AppointmentStatus
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `-1` | 状态未设置。STATUS 属性不会写入 iCalendar 文件。 |
| Cancelled | `0` | 事件已取消。它仍保留在日历中，以便通知与会者活动不会进行。 |
| Tentative | `1` | 事件为暂定。组织者尚未确认，因而可能仍会更改或取消。 |
| Confirmed | `2` | 事件已确认。组织者已承诺，预计将按计划进行。 |

## 备注

该状态描述事件是已被组织者确认、仍为暂定，还是已取消。它存储在 VEVENT 组件的 STATUS 属性中，定义见 RFC 5545。

不同于控制日历中时间显示方式的[`MSBusyStatus`](../msbusystatus/)，此值描述事件本身的状态。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.Status = AppointmentStatus.Confirmed;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


