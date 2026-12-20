---
title: "类 ReminderAttachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.ReminderAttachment 类。表示附加到提醒的文件，例如作为内联数据或 URI 提供的音频提醒声音"
type: docs
weight: 800
url: /zh/net/aspose.email.calendar/reminderattachment/
---
## ReminderAttachment class

表示附加到提醒的文件，例如音频提醒的声音，可作为内联数据或 URI 提供。

```csharp
public class ReminderAttachment
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReminderAttachment](reminderattachment/#constructor)(byte[]) | 使用内联内容初始化 `ReminderAttachment` 类的新实例。 |
| [ReminderAttachment](reminderattachment/#constructor_1)(Uri) | 初始化 `ReminderAttachment` 类的新实例，该实例通过 URI 引用其内容。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BinaryData](../../aspose.email.calendar/reminderattachment/binarydata/) { get; set; } | 获取或设置附件的内容，嵌入在日历中。设置它会清除 [`Uri`](./uri/)。 |
| [Uri](../../aspose.email.calendar/reminderattachment/uri/) { get; set; } | 获取或设置附件内容的位置。设置它会清除 [`BinaryData`](./binarydata/)。 |

## 备注

使用此类将文件附加到电子邮件或音频提醒。您可以通过两种方式指定附件内容：

* [`BinaryData`](./binarydata/) - Embed the file content directly in the calendar
* [`Uri`](./uri/) - Reference an external file location

一次只能设置这些属性中的一个。设置其中一个会自动清除另一个。

## 示例

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;

// 为音频提醒附加声音文件
reminder.Attachments.Add(new ReminderAttachment(new Uri("file://C:/sounds/alert.wav")));

// 或直接嵌入二进制数据
byte[] soundData = File.ReadAllBytes("alert.wav");
reminder.Attachments.Add(new ReminderAttachment(soundData));
```

### 另请参见

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


