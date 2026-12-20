---
title: "类 AppointmentReminderCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentReminderCollection 类。一个 AppointmentReminder 对象的集合，表示约会的提醒。"
type: docs
weight: 520
url: /zh/net/aspose.email.calendar/appointmentremindercollection/
---
## AppointmentReminderCollection class

一个 [`AppointmentReminder`](../appointmentreminder/) 对象的集合，表示约会的提醒。

```csharp
public class AppointmentReminderCollection : List<AppointmentReminder>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentReminderCollection](appointmentremindercollection/)() | 默认构造函数。 |

## 备注

此集合类提供了强类型的提醒列表，可用于管理约会的多个提醒对象。它支持标准的集合操作，例如添加、删除和遍历提醒。

使用 [`Reminders`](../appointment/reminders/) 属性来访问约会的提醒集合。

## 示例

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// 向约会添加提醒
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Display;
reminder.Description = "Meeting starting in 15 minutes";
appointment.Reminders.Add(reminder);

// 遍历提醒
foreach (var rem in appointment.Reminders)
{
    Console.WriteLine(rem.Description);
}
```

### 另请参见

* class [AppointmentReminder](../appointmentreminder/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


