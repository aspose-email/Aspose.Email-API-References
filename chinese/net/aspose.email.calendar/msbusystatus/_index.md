---
title: "枚举 MSBusyStatus"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.MSBusyStatus 枚举。定义在日历中事件时间的显示方式，供 Microsoft Outlook 和 Exchange 使用的 XMICROSOFTCDOBUSYSTATUS 属性"
type: docs
weight: 590
url: /zh/net/aspose.email.calendar/msbusystatus/
---
## MSBusyStatus enumeration

定义事件时间在日历中的显示方式，供 Microsoft Outlook 和 Exchange 使用（X-MICROSOFT-CDO-BUSYSTATUS 属性）。

```csharp
public enum MSBusyStatus
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `-1` | 状态未设置。未写入 X-MICROSOFT-CDO-BUSYSTATUS 属性。 |
| Free | `0` | 时间显示为自由。该时段对其他会议保持可用。 |
| Tentative | `1` | 时间显示为暂定。该时段有一个临时承诺，可能仍会更改。 |
| Busy | `2` | 时间显示为忙碌。该时段已被占用，其他会议不应在此安排。 |
| Oof | `3` | 时间显示为离开办公室。用户此时不在，无法使用。 |
| WorkingElsewhere | `4` | 时间显示为在其他地点工作。用户正在工作，但不在常规地点。 |

## 备注

此值控制其他用户在查看空闲/忙碌信息时看到的事件期间的可用性，例如在安排会议时。

它描述日历所有者如何显示时间。若要建议与会者应如何显示会议时间，组织者应使用[`MSIntendedStatus`](../msintendedstatus/)。若要描述事件本身的状态，请使用[`AppointmentStatus`](../appointmentstatus/)。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0),
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftBusyStatus = MSBusyStatus.Busy;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


