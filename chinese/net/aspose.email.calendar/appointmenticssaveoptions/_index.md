---
title: "类 AppointmentIcsSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentIcsSaveOptions 类。表示将约会或会议保存为 ICS iCalendar 文件的选项。"
type: docs
weight: 470
url: /zh/net/aspose.email.calendar/appointmenticssaveoptions/
---
## AppointmentIcsSaveOptions class

表示将约会或会议保存为 ICS（iCalendar）文件的选项。

```csharp
public sealed class AppointmentIcsSaveOptions : AppointmentSaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentIcsSaveOptions](appointmenticssaveoptions/#constructor)() | 使用默认设置初始化 `AppointmentIcsSaveOptions` 类的新实例。 |
| [AppointmentIcsSaveOptions](appointmenticssaveoptions/#constructor_1)(AppointmentAction) | 为指定的操作初始化 `AppointmentIcsSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Default](../../aspose.email.calendar/appointmenticssaveoptions/default/) { get; } | 获取默认 iCalendar 保存选项的新实例，`Action` 设置为 `AppointmentAction.Create`。 |
| [Action](../../aspose.email.calendar/appointmenticssaveoptions/action/) { get; set; } | 获取或设置事件是作为新建、更新还是取消保存。默认值为 `AppointmentAction.Create`。 |
| [CreateNew](../../aspose.email.calendar/appointmenticssaveoptions/createnew/) { get; set; } | 获取或设置是创建新日历（`true`，默认）还是将事件添加到现有日历的末尾（`false`）。 |
| [EndTimeZone](../../aspose.email.calendar/appointmenticssaveoptions/endtimezone/) { get; set; } | 获取或设置事件结束时的时区。设置后，它会分配给每个已写入的约会的 `EndTimeZone`。 |
| [MethodType](../../aspose.email.calendar/appointmenticssaveoptions/methodtype/) { get; set; } | 获取或设置要写入的 iCalendar METHOD。默认的 `AppointmentMethodType.None` 会保留约会的 `MethodType`。 |
| [ProductId](../../aspose.email.calendar/appointmenticssaveoptions/productid/) { get; set; } | 获取或设置创建日历的产品标识符（iCalendar PRODID 属性）。 |
| [SaveFormat](../../aspose.email.calendar/appointmentsaveoptions/saveformat/) { get; } | 获取约会将被保存的格式。 |
| [SequenceId](../../aspose.email.calendar/appointmenticssaveoptions/sequenceid/) { get; set; } | 获取或设置要写入的序列号（iCalendar SEQUENCE 属性）。默认的负值会保留约会的 `SequenceId`。 |
| [StartTimeZone](../../aspose.email.calendar/appointmenticssaveoptions/starttimezone/) { get; set; } | 获取或设置事件开始时的时区。设置后，它会分配给每个已写入的约会的 `StartTimeZone`。 |

## 备注

`AppointmentIcsSaveOptions` 类允许指定各种设置，以控制约会或会议如何保存到 iCalendar 文件中。这些选项包括设置创建模式、指定方法类型、产品标识符以及保存文件时要执行的操作。

使用 [`CreateNew`](./createnew/) 在写入新日历和向现有日历追加事件之间进行选择，这使得能够构建包含多个事件的日历。

如果要将约会另存为 Outlook 消息，请使用 [`AppointmentMsgSaveOptions`](../appointmentmsgsaveoptions/)。

## 示例

此示例演示如何使用 `AppointmentIcsSaveOptions` 创建并保存会议到 ICS 文件。

[C#]

```csharp
// 为会议创建新约会
var meeting = new Appointment(
    "Meeting Room 3 at Office Headquarters",  // Location
    "Monthly Meeting",                        // Summary
    "Please confirm your availability.",      // Description
    new DateTime(2015, 2, 8, 13, 0, 0),       // Start date
    new DateTime(2015, 2, 8, 14, 0, 0),       // End date
    "from@domain.com",                        // Organizer
    "attendees@domain.com");                  // Attendees

// 设置 ICS 文件的保存选项
var saveOptions = new AppointmentIcsSaveOptions
{
    CreateNew = true,
    MethodType = AppointmentMethodType.Request,
    ProductId = "Aspose.Email",
    Action = AppointmentAction.Create
};

// 将会议保存到 ICS 文件
meeting.Save("meeting.ics", saveOptions);
```

[Visual Basic]

```csharp
' Create a new appointment for a meeting
Dim meeting As New Appointment(
    "Meeting Room 3 at Office Headquarters",  ' Location
    "Monthly Meeting",                        ' Summary
    "Please confirm your availability.",      ' Description
    New DateTime(2015, 2, 8, 13, 0, 0),       ' Start date
    New DateTime(2015, 2, 8, 14, 0, 0),       ' End date
    "from@domain.com",                        ' Organizer
    "attendees@domain.com")                   ' Attendees

' Set the save options for ICS file
Dim saveOptions As New AppointmentIcsSaveOptions With {
    .CreateNew = True,
    .MethodType = AppointmentMethodType.Request,
    .ProductId = "Aspose.Email",
    .Action = AppointmentAction.Create
}

' Save the meeting to an ICS file
meeting.Save("meeting.ics", saveOptions)
```

### 另请参见

* class [AppointmentSaveOptions](../appointmentsaveoptions/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


