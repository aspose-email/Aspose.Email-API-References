---
title: "Enum ReminderAction"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderAction enum. Defines what happens when a reminder triggers the iCalendar ACTION property"
type: docs
weight: 790
url: /zh/net/aspose.email.calendar/reminderaction/
---
## ReminderAction enumeration

定义提醒触发时的行为（iCalendar ACTION 属性）。

```csharp
public enum ReminderAction
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Audio | `0` | Plays a sound. Use with [`Attachments`](../appointmentreminder/attachments/) to specify the sound file. |
| Display | `1` | Shows a message dialog. The message text is specified in [`Description`](../appointmentreminder/description/). |
| Email | `2` | Sends an email notification. Use [`Attendees`](../appointmentreminder/attendees/) to specify recipients and [`Description`](../appointmentreminder/description/) for the message body. |
| Procedure | `3` | Runs a procedure or script. Not commonly supported by all calendar applications. |
| None | `4` | 不执行任何操作。当提醒触发时不会产生通知。 |

## 备注

这些值决定提醒触发时的通知类型。每种操作类型支持不同的属性——例如，电子邮件操作支持[`Attendees`](../appointmentreminder/attendees/)和[`Attachments`](../appointmentreminder/attachments/)，而音频操作则支持用于声音文件的[`Attachments`](../appointmentreminder/attachments/)。

使用[`Action`](../appointmentreminder/action/)属性来设置提醒的通知方式。

## 示例

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Description = "Meeting starting soon";
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


