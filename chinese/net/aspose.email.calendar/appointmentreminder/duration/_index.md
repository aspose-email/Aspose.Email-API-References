---
title: "AppointmentReminder.Duration"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentReminder 属性。获取或设置提醒重复之间的间隔。请与 Repeat 一起使用。"
type: docs
weight: 70
url: /zh/net/aspose.email.calendar/appointmentreminder/duration/
---
## AppointmentReminder.Duration property

获取或设置提醒重复之间的间隔。请与 `Repeat` 一起使用。

```csharp
public ReminderDuration Duration { get; set; }
```

### Property Value

一个 [`ReminderDuration`](../../reminderduration/) 表示两次重复之间的延迟，若提醒不重复则为 `null`。

## 备注

仅当 [`Repeat`](../repeat/) 大于零时才写入持续时间，因为单独的重复间隔没有意义。

### 另请参见

* class [ReminderDuration](../../reminderduration/)
* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


