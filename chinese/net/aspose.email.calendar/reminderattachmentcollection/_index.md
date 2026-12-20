---
title: "类 ReminderAttachmentCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderAttachmentCollection 类。表示附加到提醒的 ReminderAttachment 对象列表"
type: docs
weight: 810
url: /zh/net/aspose.email.calendar/reminderattachmentcollection/
---
## ReminderAttachmentCollection class

表示附加到提醒的 [`ReminderAttachment`](../reminderattachment/) 对象列表。

```csharp
public class ReminderAttachmentCollection : List<ReminderAttachment>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReminderAttachmentCollection](reminderattachmentcollection/)() | 默认构造函数。 |

## 备注

该集合保存单个 [`AppointmentReminder`](../appointmentreminder/) 的附件，例如音频提醒播放的声音文件或电子邮件提醒发送的文件。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Audio;
reminder.Attachments.Add(new ReminderAttachment(new Uri("file:///sounds/alarm.wav")));
```

### 另请参见

* class [ReminderAttachment](../reminderattachment/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


