---
title: "枚举 AppointmentSaveFormat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentSaveFormat 枚举。指定约会可以保存的格式"
type: docs
weight: 530
url: /zh/net/aspose.email.calendar/appointmentsaveformat/
---
## AppointmentSaveFormat enumeration

指定约会可以保存的格式。

```csharp
public enum AppointmentSaveFormat
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Ics | `0` | iCalendar（ICS）格式。与大多数日历应用兼容的标准日历格式。 |
| Msg | `1` | Outlook 消息（MSG）格式。Microsoft Outlook 专用的格式，可保留额外的 MAPI 属性。 |

## 备注

这些值决定将 [`Appointment`](../appointment/) 保存到文件或流时的输出格式。通过指定相应的保存选项（[`AppointmentIcsSaveOptions`](../appointmenticssaveoptions/) 用于 ICS，或 [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/) 用于 MSG），配合 [`Save`](../appointment/save/) 方法使用。

## 示例

[C#]

```csharp
var appointment = new Appointment("Room 112", new DateTime(2026, 10, 31, 14, 0, 0), 
    new DateTime(2026, 10, 31, 15, 0, 0), organizer, attendees);

// 另存为 ICS 文件
appointment.Save("appointment.ics", new AppointmentIcsSaveOptions());

// 另存为 MSG 文件
appointment.Save("appointment.msg", new AppointmentMsgSaveOptions());
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


