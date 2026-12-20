---
title: "类 MsgSaveOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MsgSaveOptions 类。将 MailMessage 保存为 Outlook MSG 格式（使用 ANSI 或 Unicode 字符串）或保存为 Outlook 模板 OFT 的选项"
type: docs
weight: 18260
url: /zh/net/aspose.email/msgsaveoptions/
---
## MsgSaveOptions class

将 [`MailMessage`](../mailmessage/) 保存为 Outlook MSG 格式（使用 ANSI 或 Unicode 字符串）或保存为 Outlook 模板（OFT）的选项。

```csharp
public class MsgSaveOptions : SaveOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MsgSaveOptions](msgsaveoptions/)(MailMessageSaveType) | 为指定的格式初始化 `MsgSaveOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CustomProgressHandler](../../aspose.email/saveoptions/customprogresshandler/) { get; set; } | 获取或设置在保存过程中调用的处理程序。 |
| [MailMessageSaveType](../../aspose.email/saveoptions/mailmessagesavetype/) { get; set; } | 获取或设置选项保存的格式。 |
| [PreserveOriginalDates](../../aspose.email/msgsaveoptions/preserveoriginaldates/) { get; set; } | 获取或设置一个值，指示是否保留消息的日期。当 `false` 时，创建和修改日期将设置为保存时的时间。默认值为 `true`。 |

## 备注

从 [`DefaultMsgUnicode`](../saveoptions/defaultmsgunicode/)、[`DefaultMsg`](../saveoptions/defaultmsg/) 或 [`DefaultOft`](../saveoptions/defaultoft/) 获取预设选项。

## 示例

以下示例展示了如何以保留日期的方式保存为 MSG。

[C#]

```csharp
// 通过指定 MessageFormat 初始化并加载现有的 EML 文件
var eml = MailMessage.Load("Message.eml");

// 以保留日期的方式保存为 msg
var msgSaveOptions = new MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode)
{
    PreserveOriginalDates = true
};

eml.Save("outTest_out.msg", msgSaveOptions);
```

[Visual Basic]

```csharp
' Initialize and Load an existing EML file by specifying the MessageFormat
Dim eml = MailMessage.Load("Message.eml")

' Save as msg with preserved dates
    Dim msgSaveOptions = New MsgSaveOptions(MailMessageSaveType.OutlookMessageFormatUnicode) With {
        .PreserveOriginalDates = True
    }

eml.Save("outTest_out.msg", msgSaveOptions)
```

### 另请参见

* class [SaveOptions](../saveoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


