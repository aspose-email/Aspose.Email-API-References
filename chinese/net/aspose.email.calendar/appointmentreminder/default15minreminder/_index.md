---
title: "AppointmentReminder.Default15MinReminder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentReminder 属性。获取一个在事件开始前 15 分钟显示消息的新提醒"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar/appointmentreminder/default15minreminder/
---
## AppointmentReminder.Default15MinReminder property

获取一个在事件开始前 15 分钟显示消息的新提醒。

```csharp
public static AppointmentReminder Default15MinReminder { get; }
```

### Property Value

一个 [`AppointmentReminder`](../)，其 [`Action`](../action/) 为 Display，且其 [`Trigger`](../trigger/) 为事件开始前 15 分钟。

## 备注

每次调用都会返回一个新实例，因此此处返回的提醒可以更改而不影响其他任何事件。

## 示例

[C#]

```csharp
appointment.Reminders.Add(AppointmentReminder.Default15MinReminder);
```

### 另请参见

* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


