---
title: "类 ReminderAttendeeCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderAttendeeCollection 类。表示由提醒通知的 ReminderAttendee 对象列表。"
type: docs
weight: 830
url: /zh/net/aspose.email.calendar/reminderattendeecollection/
---
## ReminderAttendeeCollection class

表示由提醒通知的 [`ReminderAttendee`](../reminderattendee/) 对象列表。

```csharp
public class ReminderAttendeeCollection : List<ReminderAttendee>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReminderAttendeeCollection](reminderattendeecollection/)() | 默认构造函数。 |

## 备注

该集合保存单个 [`AppointmentReminder`](../appointmentreminder/) 的收件人。它用于电子邮件提醒，其中列表中的每个与会者都会收到提醒消息。

它派生自 List，因此所有列表操作，如 `Add`、`Remove`、`Count` 和索引，均可使用。

## 示例

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));
```

### 另请参见

* class [ReminderAttendee](../reminderattendee/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


