---
title: "类 ReminderAttendee"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderAttendee 类。表示电子邮件提醒的收件人"
type: docs
weight: 820
url: /zh/net/aspose.email.calendar/reminderattendee/
---
## ReminderAttendee class

表示电子邮件提醒的收件人。

```csharp
public class ReminderAttendee
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReminderAttendee](reminderattendee/)(string) | 初始化 `ReminderAttendee` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email.calendar/reminderattendee/address/) { get; set; } | 获取或设置收件人的电子邮件地址。 |

## 备注

使用此类来指定电子邮件类型提醒（Email）的收件人。每个提醒可以在 [`Attendees`](../appointmentreminder/attendees/) 集合中指定多个与会者。

在创建对象时会验证提供的电子邮件地址，以确保它是有效的 SMTP 地址。

## 示例

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Description = "Meeting starting soon";

// 添加收件人
reminder.Attendees.Add(new ReminderAttendee("attendee1@domain.com"));
reminder.Attendees.Add(new ReminderAttendee("attendee2@domain.com"));

// 添加到约会
appointment.Reminders.Add(reminder);
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


