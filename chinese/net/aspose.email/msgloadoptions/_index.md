---
title: "类 MsgLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MsgLoadOptions 类。提供用于控制 MailMessage 实例如何从 MSG 格式加载的选项。此类允许您自定义 Outlook MSG 文件的加载行为，包括 TNEF 附件处理、RTF 正文保留、电子邮件地址保留以及超时配置。"
type: docs
weight: 18250
url: /zh/net/aspose.email/msgloadoptions/
---
## MsgLoadOptions class

提供用于控制 [`MailMessage`](../mailmessage/) 实例如何从 MSG 格式加载的选项。此类允许您自定义 Outlook MSG 文件的加载行为，包括 TNEF 附件处理、RTF 正文保留、电子邮件地址保留以及超时配置。

```csharp
public class MsgLoadOptions : LoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MsgLoadOptions](msgloadoptions/)() | 使用默认选项初始化 `MsgLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [DeferAttachmentContent](../../aspose.email/msgloadoptions/deferattachmentcontent/) { get; set; } | 获取或设置一个值，指示是否在需要时读取附件内容，而不是在加载消息时将其加载到内存中。默认值为 false。 |
| [DeferralThreshold](../../aspose.email/msgloadoptions/deferralthreshold/) { get; set; } | 获取或设置以字节为单位的大小，从该大小开始 [`DeferAttachmentContent`](./deferattachmentcontent/) 生效；较小的附件始终一次性加载。默认值为 4096。 |
| [KeepOriginalEmailAddresses](../../aspose.email/msgloadoptions/keeporiginalemailaddresses/) { get; set; } | 获取或设置一个值，指示发送者和收件人地址是否直接取自消息的传输头。当 `false`（默认）时，地址将从消息的 MAPI 属性重新构建。 |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [PreserveRtfContent](../../aspose.email/msgloadoptions/preservertfcontent/) { get; set; } | 获取或设置一个值，指示 MSG 文件的 RTF 正文是否保留在加载的消息中。默认值为 `false`。 |
| [PreserveTnefAttachments](../../aspose.email/msgloadoptions/preservetnefattachments/) { get; set; } | 获取或设置一个值，指示是否将 TNEF 附件 (winmail.dat) 保持原样而不解码为文件。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |
| [Timeout](../../aspose.email/msgloadoptions/timeout/) { get; set; } | 获取或设置在转换期间格式化正文的时间限制（毫秒）。默认值为 3000（3 秒）。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [TimeoutReached](../../aspose.email/msgloadoptions/timeoutreached/) | 当格式化正文的时间超过 [`Timeout`](./timeout/) 时发生。 |

## 备注

使用此类结合 [`Load`](../mailmessage/load/) 来加载 Outlook MSG 文件并控制各种加载选项。MSG 是 Outlook 消息的原生格式，可能包含各种 Outlook 特定功能。[`PreserveTnefAttachments`](./preservetnefattachments/) 属性控制 TNEF 处理，[`PreserveRtfContent`](./preservertfcontent/) 保持 RTF 正文格式，而 [`Timeout`](./timeout/) 限制转换时间。

## 示例

以下示例展示了如何使用 MsgLoadOptions 加载带有自定义设置的 Outlook MSG 文件。

[C#]

```csharp
// 使用自定义设置创建 MSG 加载选项
var loadOptions = new MsgLoadOptions()
{
    PreserveTnefAttachments = true,
    PreserveRtfContent = true,
    KeepOriginalEmailAddresses = true,
    Timeout = 5000
};

// 处理超时事件
loadOptions.TimeoutReached += (sender, e) =>
{
    Console.WriteLine("Message loading timed out");
};

// 使用自定义选项加载 MSG 文件
using (MailMessage message = MailMessage.Load("message.msg", loadOptions))
{
    // 转换为 EML 格式
    message.Save("output.eml", SaveOptions.DefaultEml);
}
```

[Visual Basic]

```csharp
' Create MSG load options with custom settings
Dim loadOptions As New MsgLoadOptions() With {
    .PreserveTnefAttachments = True,
    .PreserveRtfContent = True,
    .KeepOriginalEmailAddresses = True,
    .Timeout = 5000
}

' Handle timeout event
AddHandler loadOptions.TimeoutReached, Sub(sender, e)
                                            Console.WriteLine("Message loading timed out")
                                        End Sub

' Load MSG file with custom options
Using message As MailMessage = MailMessage.Load("message.msg", loadOptions)
    ' Convert to EML format
    message.Save("output.eml", SaveOptions.DefaultEml)
End Using
```

### 另请参见

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


