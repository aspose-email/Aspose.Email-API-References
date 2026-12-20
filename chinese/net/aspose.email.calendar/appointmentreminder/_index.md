---
title: "类 AppointmentReminder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentReminder 类。表示 iCalendar VALARM 组件的事件提醒"
type: docs
weight: 510
url: /zh/net/aspose.email.calendar/appointmentreminder/
---
## AppointmentReminder class

表示事件的提醒（iCalendar VALARM 组件）。

```csharp
public class AppointmentReminder
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentReminder](appointmentreminder/)() | 初始化 `AppointmentReminder` 类的新实例，且其与会者和附件集合为空。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Default15MinReminder](../../aspose.email.calendar/appointmentreminder/default15minreminder/) { get; } | 获取一个在事件开始前 15 分钟显示消息的新提醒。 |
| [Action](../../aspose.email.calendar/appointmentreminder/action/) { get; set; } | 获取或设置提醒触发时的操作，例如显示消息或发送电子邮件。 |
| [Attachments](../../aspose.email.calendar/appointmentreminder/attachments/) { get; } | 获取提醒附带的文件，例如音频提醒的声音文件。 |
| [Attendees](../../aspose.email.calendar/appointmentreminder/attendees/) { get; } | 获取电子邮件提醒的收件人。 |
| [Description](../../aspose.email.calendar/appointmentreminder/description/) { get; set; } | 获取或设置提醒的文本：要显示的消息或电子邮件提醒的正文。 |
| [Duration](../../aspose.email.calendar/appointmentreminder/duration/) { get; set; } | 获取或设置提醒重复之间的间隔。请与 `Repeat` 一起使用。 |
| [Repeat](../../aspose.email.calendar/appointmentreminder/repeat/) { get; set; } | 获取或设置提醒首次触发后再次重复的次数。请与 `Duration` 一起使用。 |
| [Summary](../../aspose.email.calendar/appointmentreminder/summary/) { get; set; } | 获取或设置提醒的简短摘要，用作电子邮件提醒的主题。 |
| [Trigger](../../aspose.email.calendar/appointmentreminder/trigger/) { get; set; } | 获取或设置提醒触发的时间。 |

## 备注

提醒指示日历应用在事件前后某个时刻执行操作，例如显示消息、播放声音或发送电子邮件。将提醒添加到 [`Reminders`](../appointment/reminders/)；一个事件可以包含多个提醒。

提醒由两个属性定义：[`Action`](./action/) 表示发生的操作，[`Trigger`](./trigger/) 表示触发的时间。将 [`Duration`](./duration/) 与 [`Repeat`](./repeat/) 一起设置，可使提醒多次触发。

使用 [`Default15MinReminder`](./default15minreminder/) 以处理在事件开始前十五分钟显示的常见情况。

## 示例

此示例添加了一个在事件开始前一小时发送电子邮件的提醒。

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;
reminder.Summary = "Monthly meeting";
reminder.Description = "The monthly meeting starts in one hour.";
reminder.Trigger = new ReminderTrigger(
    new ReminderDuration(new TimeSpan(-1, 0, 0)),
    ReminderRelated.Start);
reminder.Attendees.Add(new ReminderAttendee("attendee@domain.com"));

appointment.Reminders.Add(reminder);
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


