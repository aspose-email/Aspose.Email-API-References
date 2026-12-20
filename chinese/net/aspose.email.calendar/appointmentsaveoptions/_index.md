---
title: "类 AppointmentSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentSaveOptions 类。约会保存选项的基类，使用 AppointmentIcsSaveOptions 或 AppointmentMsgSaveOptions"
type: docs
weight: 540
url: /zh/net/aspose.email.calendar/appointmentsaveoptions/
---
## AppointmentSaveOptions class

约会保存选项的基类；使用 [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) 或 [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/)。

```csharp
public abstract class AppointmentSaveOptions
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | 获取约会将被保存的格式。 |

## 备注

此抽象类提供将约会保存为不同格式的基础功能。您不应直接实例化此类；请改用其派生类之一：

* [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) for saving to iCalendar (ICS) format
* [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/) for saving to Outlook message (MSG) format

## 示例

[C#]

```csharp
var appointment = new Appointment("Meeting", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// 使用 AppointmentIcsSaveOptions 以获得 ICS 格式
appointment.Save("appointment.ics", new AppointmentIcsSaveOptions());

// 使用 AppointmentMsgSaveOptions 以获得 MSG 格式
appointment.Save("appointment.msg", new AppointmentMsgSaveOptions());
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


