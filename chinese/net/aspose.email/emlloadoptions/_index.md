---
title: "类 EmlLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.EmlLoadOptions 类。提供控制 MailMessage 实例如何从 EML 格式加载的选项。此类允许您自定义特定 EML 功能的加载行为，例如 TNEF 附件处理和嵌入消息的保留。"
type: docs
weight: 16140
url: /zh/net/aspose.email/emlloadoptions/
---
## EmlLoadOptions class

提供控制 [`MailMessage`](../mailmessage/) 实例如何从 EML 格式加载的选项。此类允许您自定义特定 EML 功能的加载行为，例如 TNEF 附件处理和嵌入消息的保留。

```csharp
public class EmlLoadOptions : LoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmlLoadOptions](emlloadoptions/)() | 使用默认选项初始化 `EmlLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [PreserveTnefAttachments](../../aspose.email/emlloadoptions/preservetnefattachments/) { get; set; } | 获取或设置一个值，指示是否将 TNEF 附件 (winmail.dat) 保持原样而不解码为文件。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |

## 备注

将此类与 [`Load`](../mailmessage/load/) 一起使用，以指定自定义加载选项。继承自 [`LoadOptions`](../loadoptions/)，并通过诸如 [`PreserveTnefAttachments`](./preservetnefattachments/) 等属性添加 EML 特定配置。

## 示例

以下示例展示了如何将 EML 转换为 MSG。

[C#]

```csharp
// 初始化 EmlLoadOptions
var emlLoadOptions = new EmlLoadOptions()
       {
               PreserveTnefAttachments = true,
               PreserveEmbeddedMessageFormat = true
       };

// 使用 EmlLoadOptions 初始化 MailMessage
using (MailMessage message = MailMessage.Load("TestEml.eml", emlLoadOptions))
{
	// 将 EML 转换为 MSG
	message.Save("output.msg", SaveOptions.DefaultMsg);
}
```

[Visual Basic]

```csharp
' Initialize EmlLoadOptions
Dim emlLoadOptions = New EmlLoadOptions() With
{
             .PreserveTnefAttachments = True,
             .PreserveEmbeddedMessageFormat = True
       }

' Initialize MailMessage with EmlLoadOptions
Using message As MailMessage = MailMessage.Load("TestEml.eml", emlLoadOptions)
	' Convert EML to MSG
	message.Save("output.msg", SaveOptions.DefaultMsg)
End Using
```

### 另请参见

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


