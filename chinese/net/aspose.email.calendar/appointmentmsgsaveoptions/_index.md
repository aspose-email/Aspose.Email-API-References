---
title: "类 AppointmentMsgSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentMsgSaveOptions 类。表示将约会或会议保存为 Outlook 消息 MSG 文件的选项。"
type: docs
weight: 500
url: /zh/net/aspose.email.calendar/appointmentmsgsaveoptions/
---
## AppointmentMsgSaveOptions class

表示将约会或会议保存为 Outlook 消息（MSG）文件的选项。

```csharp
public sealed class AppointmentMsgSaveOptions : AppointmentSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentMsgSaveOptions](appointmentmsgsaveoptions/)() | 使用默认设置初始化 `AppointmentMsgSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | 获取约会将被保存的格式。 |

## 备注

此类用于将 iCalendar 事件转换为 Outlook 兼容的消息格式，同时保留重要的事件细节，例如组织者、与会者及其响应状态、重复模式和提醒。

It has no settings of its own beyond the inherited [`SaveFormat`](../appointmentsaveoptions/saveformat/), which is always Msg. To save to iCalendar format instead, and to control how that file is written, use [`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/).

## 示例

This example demonstrates how to load an event from an ICS file and save it as a .msg file using `AppointmentMsgSaveOptions`.

[C#]

```csharp
// Load the calendar event from an ICS file
var calendarEvent = Appointment.Load("event.ics");

// Save the event as a .msg file using AppointmentMsgSaveOptions
calendarEvent.Save("event.msg", new AppointmentMsgSaveOptions());
```

[Visual Basic]

```csharp
' Load the calendar event from an ICS file
Dim calendarEvent As Appointment = Appointment.Load("event.ics")

' Save the event as a .msg file using AppointmentMsgSaveOptions
calendarEvent.Save("event.msg", New AppointmentMsgSaveOptions())
```

### 另请参见

* class [AppointmentSaveOptions](../appointmentsaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


