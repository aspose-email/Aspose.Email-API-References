---
title: "枚举 MSIntendedStatus"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.MSIntendedStatus 枚举。定义组织者希望与会者如何显示会议时间，供 Microsoft Outlook 和 Exchange 使用的 XMICROSOFTCDOINTENDEDSTATUS 属性。"
type: docs
weight: 610
url: /zh/net/aspose.email.calendar/msintendedstatus/
---
## MSIntendedStatus enumeration

定义组织者希望与会者显示会议时间的方式，供 Microsoft Outlook 和 Exchange 使用（X-MICROSOFT-CDO-INTENDEDSTATUS 属性）。

```csharp
public enum MSIntendedStatus
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| NotDefined | `-1` | 未设置状态。日历应用程序将使用与会者的默认行为。 |
| Free | `0` | 时间显示为空闲。该时段可用且未安排。 |
| Tentative | `1` | 时间显示为暂定。该时段有一个可能会更改的暂定承诺。 |
| Busy | `2` | 时间显示为忙碌。该时段有已确认的约会或会议。 |
| Oof | `3` | 时间显示为离开办公室。该时段表示离开办公室状态（OOF）。 |
| WorkingElsewhere | `4` | 时间显示为在其他地点工作。该时段表示远程工作或在不同地点工作。 |

## 备注

此属性指示组织者对会议时间在与会者日历中显示方式的意图。它允许组织者建议与会者如何标记其会议可用性。

例如，组织者可以将其设置为 Busy，以建议与会者将日历标记为忙碌，即使与会者的默认设置是将暂定事件显示为暂定。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);
appointment.MicrosoftIntendedStatus = MSIntendedStatus.Busy;
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


