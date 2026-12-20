---
title: "类 AppointmentLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.AppointmentLoadOptions 类。表示从 ICS iCalendar 文件加载约会的选项"
type: docs
weight: 480
url: /zh/net/aspose.email.calendar/appointmentloadoptions/
---
## AppointmentLoadOptions class

表示从 ICS（iCalendar）文件加载约会的选项。

```csharp
public class AppointmentLoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [AppointmentLoadOptions](appointmentloadoptions/)() | 使用默认设置初始化 `AppointmentLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ApplyLocalTZ](../../aspose.email.calendar/appointmentloadoptions/applylocaltz/) { get; set; } | 获取或设置是否将事件的开始和结束时间转换为计算机的本地时区。默认值为 `false`。 |
| [DetectEncoding](../../aspose.email.calendar/appointmentloadoptions/detectencoding/) { get; set; } | 获取或设置是否从字节顺序标记 (BOM) 检测数据的文本编码。默认值为 `false`。 |
| [EventIndex](../../aspose.email.calendar/appointmentloadoptions/eventindex/) { get; set; } | 获取或设置在日历包含多个事件时要加载的事件 (VEVENT) 的零基索引。对于 [`CalendarReader`](../calendarreader/)，它是要读取的第一个事件的索引。默认值为 0。 |
| [IgnoreSmtpAddressCheck](../../aspose.email.calendar/appointmentloadoptions/ignoresmtpaddresscheck/) { get; set; } | 获取或设置是否跳过对与会者电子邮件地址的验证。当 `false` 时，非有效 SMTP 地址的与会者地址会导致异常。默认值为 `true`。 |

## 备注

`AppointmentLoadOptions` 类提供可配置的选项，以自定义从 iCalendar 文件加载约会的方式。这些选项包括检测文件编码、应用本地时区以及在加载过程中忽略 SMTP 地址验证。

## 示例

此示例演示如何配置和使用 `AppointmentLoadOptions` 以自定义设置加载约会。

[C#]

```csharp
// 使用自定义设置创建 AppointmentLoadOptions 的实例
var loadOptions = new AppointmentLoadOptions
{
    DetectEncoding = true,
    ApplyLocalTZ = true,
    IgnoreSmtpAddressCheck = true
};

// 使用指定的加载选项从 ICS 文件加载约会
var appointment = Appointment.Load("appRequest.ics", loadOptions);
```

[Visual Basic]

```csharp
' Create an instance of AppointmentLoadOptions with custom settings
Dim loadOptions As New AppointmentLoadOptions With {
    .DetectEncoding = True,
    .ApplyLocalTZ = True,
    .IgnoreSmtpAddressCheck = True
}

' Load the appointment from the ICS file using the specified load options
Dim appointment As Appointment = Appointment.Load("appRequest.ics", loadOptions)
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


