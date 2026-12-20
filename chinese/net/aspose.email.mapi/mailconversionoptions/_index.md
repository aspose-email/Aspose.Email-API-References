---
title: "类 MailConversionOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MailConversionOptions 类。控制 MapiMessage 如何转换为 MailMessage 的选项"
type: docs
weight: 16780
url: /zh/net/aspose.email.mapi/mailconversionoptions/
---
## MailConversionOptions class

控制 [`MapiMessage`](../mapimessage/) 如何转换为 [`MailMessage`](../../aspose.email/mailmessage/) 的选项。

```csharp
public class MailConversionOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailConversionOptions](mailconversionoptions/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ConvertAsTnef](../../aspose.email.mapi/mailconversionoptions/convertastnef/) { get; set; } | 获取或设置一个值，指示是否将 MAPI 消息作为 TNEF (winmail.dat) 附件携带在生成的 MailMessage 中，以保留 Outlook 特定数据。默认值为 `false`。 |
| [KeepOriginalEmailAddresses](../../aspose.email.mapi/mailconversionoptions/keeporiginalemailaddresses/) { get; set; } | 获取或设置一个值，指示发送者和收件人地址是否直接取自消息的传输头。当 `false`（默认）时，地址将从消息的 MAPI 属性重新构建。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email.mapi/mailconversionoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示嵌入的消息是否保持 MSG 格式而不是转换为 EML。默认值为 `false`。 |
| [PreserveRtfContent](../../aspose.email.mapi/mailconversionoptions/preservertfcontent/) { get; set; } | 获取或设置一个值，指示消息的 RTF 正文是否保留在 MailMessage 中。默认值为 `false`。 |
| [Timeout](../../aspose.email.mapi/mailconversionoptions/timeout/) { get; set; } | 获取或设置转换期间格式化消息正文的时间限制（毫秒）。默认值为 3000（3 秒）。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [TimeoutReached](../../aspose.email.mapi/mailconversionoptions/timeoutreached/) | 当格式化消息正文的时间超过 [`Timeout`](./timeout/) 时触发。 |

## 备注

将实例传递给 [`ToMailMessage`](../mapimessage/tomailmessage/)。

## 示例

以下示例展示了如何使用 MailConversionOptions 将 MapiMessage 转换为具有自定义设置的 MailMessage。

[C#]

```csharp
// 从文件加载 MapiMessage
MapiMessage mapiMessage = MapiMessage.FromFile("message.msg");

// 使用自定义设置创建转换选项
var conversionOptions = new MailConversionOptions()
{
    ConvertAsTnef = true,
    PreserveEmbeddedMessageFormat = true,
    PreserveRtfContent = true,
    KeepOriginalEmailAddresses = true,
    Timeout = 5000
};

// 处理超时事件
conversionOptions.TimeoutReached += (sender, e) =>
{
    Console.WriteLine("Conversion timed out");
};

// 使用自定义选项将 MapiMessage 转换为 MailMessage
MailMessage mailMessage = mapiMessage.ToMailMessage(conversionOptions);

// 另存为 EML
mailMessage.Save("output.eml", SaveOptions.DefaultEml);
```

[Visual Basic]

```csharp
' Load a MapiMessage from file
Dim mapiMessage As MapiMessage = MapiMessage.FromFile("message.msg")

' Create conversion options with custom settings
Dim conversionOptions As New MailConversionOptions() With {
    .ConvertAsTnef = True,
    .PreserveEmbeddedMessageFormat = True,
    .PreserveRtfContent = True,
    .KeepOriginalEmailAddresses = True,
    .Timeout = 5000
}

' Handle timeout event
AddHandler conversionOptions.TimeoutReached, Sub(sender, e)
                                                    Console.WriteLine("Conversion timed out")
                                                End Sub

' Convert MapiMessage to MailMessage with custom options
Dim mailMessage As MailMessage = mapiMessage.ToMailMessage(conversionOptions)

' Save as EML
mailMessage.Save("output.eml", SaveOptions.DefaultEml)
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


