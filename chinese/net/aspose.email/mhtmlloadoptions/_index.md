---
title: "类 MhtmlLoadOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MhtmlLoadOptions 类。提供控制 MailMessage 实例如何从 MHTML 格式加载的选项。此类允许您自定义 MHTML MIME HTML 文件的加载行为，特别是处理可能嵌入在消息中的 TNEF 附件。"
type: docs
weight: 18120
url: /zh/net/aspose.email/mhtmlloadoptions/
---
## MhtmlLoadOptions class

提供控制 [`MailMessage`](../mailmessage/) 实例如何从 MHTML 格式加载的选项。此类允许您自定义 MHTML（MIME HTML）文件的加载行为，特别是处理可能嵌入在消息中的 TNEF 附件。

```csharp
public class MhtmlLoadOptions : LoadOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MhtmlLoadOptions](mhtmlloadoptions/)() | 使用默认选项初始化 `MhtmlLoadOptions` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | 获取此选项对象加载的格式，由其类决定：EML、MSG、MHTML、HTML 等。 |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | 获取或设置用于主题和正文的编码，无论消息声明为何。默认值为 `null`：使用声明的编码。 |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | 获取或设置一个值，指示加载时嵌入的消息是否保留其原始格式（EML 或 MSG）。默认值为 `false`。 |
| [PreserveTnefAttachments](../../aspose.email/mhtmlloadoptions/preservetnefattachments/) { get; set; } | 获取或设置一个值，指示是否将 TNEF 附件 (winmail.dat) 保持原样而不解码为文件。默认值为 `false`。 |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | 获取或设置一个值，指示在加载已签名的消息时是否移除数字签名。 |

## 备注

使用此类配合 [`Load`](../mailmessage/load/) 加载 MHTML 文件并控制 TNEF 附件的处理。MHTML 是一种将 HTML 内容和嵌入资源合并为单个文件的网页存档格式。[`PreserveTnefAttachments`](./preservetnefattachments/) 属性控制是否对 TNEF 附件 (winmail.dat) 进行解码或保持原样。

### 另请参见

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


