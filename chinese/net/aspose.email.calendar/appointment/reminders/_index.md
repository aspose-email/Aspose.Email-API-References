---
title: "Appointment.Reminders"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Appointment 属性。获取事件的提醒警报"
type: docs
weight: 240
url: /zh/net/aspose.email.calendar/appointment/reminders/
---
## Appointment.Reminders property

获取事件的提醒（闹钟）。

```csharp
public AppointmentReminderCollection Reminders { get; }
```

### Property Value

一个 [`AppointmentReminderCollection`](../../appointmentremindercollection/)，包含事件的闹钟，对于新预约则为空。

## 备注

该集合作为属性是只读的，但其内容可以更改。一个事件可以携带多个提醒，每个提醒都有自己的操作和触发条件。

## 示例

[C#]

```csharp
appointment.Reminders.Add(AppointmentReminder.Default15MinReminder);
```

### 另请参见

* class [AppointmentReminderCollection](../../appointmentremindercollection/)
* class [Appointment](../)
* namespace [Aspose.Email.Calendar](../../appointment/)
* assembly [Aspose.Email](../../../)


