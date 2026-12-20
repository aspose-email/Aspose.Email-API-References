---
title: "AppointmentReminder.Action"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AppointmentReminder 属性。获取或设置提醒触发时的操作，例如显示消息或发送电子邮件。"
type: docs
weight: 30
url: /zh/net/aspose.email.calendar/appointmentreminder/action/
---
## AppointmentReminder.Action property

获取或设置提醒触发时的操作，例如显示消息或发送电子邮件。

```csharp
public ReminderAction Action { get; set; }
```

### Property Value

一个 [`ReminderAction`](../../reminderaction/) 值；默认是 None。

## 备注

该操作决定使用哪些其他属性：Display 需要 [`Description`](../description/)，Email 需要 [`Summary`](../summary/)、[`Description`](../description/) 和 [`Attendees`](../attendees/)，Audio 可能使用来自 [`Attachments`](../attachments/) 的音频文件。

### 另请参见

* enum [ReminderAction](../../reminderaction/)
* class [AppointmentReminder](../)
* namespace [Aspose.Email.Calendar](../../appointmentreminder/)
* assembly [Aspose.Email](../../../)


