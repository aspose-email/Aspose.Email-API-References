---
title: "类 Attachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Attachment 类。表示可以添加到 MailMessage 的电子邮件附件。此类提供管理附件内容、名称、内容类型、编码和内容处置的功能。它支持包括常规文件、嵌入式消息（message/rfc822）和 TNEF 格式消息在内的各种附件类型。"
type: docs
weight: 330
url: /zh/net/aspose.email/attachment/
---
## Attachment class

表示可以添加到 [`MailMessage`](../mailmessage/) 的电子邮件附件。此类提供管理附件内容、名称、内容类型、编码和内容处置的功能。它支持包括常规文件、嵌入式消息（message/rfc822）和 TNEF 格式消息在内的各种附件类型。

```csharp
public class Attachment : AttachmentBase, IAttachment, IPreferredTextEncodingProvider
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Attachment](attachment/#constructor_3)(string) | 使用文件内容初始化 `Attachment` 类的新实例。 |
| [Attachment](attachment/#constructor)(Stream, ContentType) | 使用流的内容初始化 `Attachment` 类的新实例。 |
| [Attachment](attachment/#constructor_1)(Stream, string) | 使用流的内容初始化 `Attachment` 类的新实例。 |
| [Attachment](attachment/#constructor_4)(string, ContentType) | 使用文件内容初始化 `Attachment` 类的新实例。 |
| [Attachment](attachment/#constructor_5)(string, string) | 使用文件内容初始化 `Attachment` 类的新实例。 |
| [Attachment](attachment/#constructor_2)(Stream, string, string) | 使用流的内容初始化 `Attachment` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ContentDisposition](../../aspose.email/attachment/contentdisposition/) { get; } | 获取附件的 `Content-Disposition` 头部，该头部指示它是内联显示还是作为文件，并包含其文件名和日期。 |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | 获取或设置该部分的内容 ID，HTML 通过 `cid:` URL 引用它。 |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | 获取或设置保存内容的流。 |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | 获取或设置该部分的内容类型：其媒体类型、名称和字符集。 |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | 获取该部分的 MIME 头。 |
| [IsEmbeddedMessage](../../aspose.email/attachment/isembeddedmessage/) { get; } | 获取一个值，指示附件是否为已附加的电子邮件消息（`message/rfc822`）。 |
| [IsTnef](../../aspose.email/attachment/istnef/) { get; } | 获取一个值，指示附件是否为 TNEF 编码的消息（winmail.dat）。 |
| [IsUri](../../aspose.email/attachment/isuri/) { get; } | 获取一个值，指示附件是指向其他位置内容的链接，而不是内容本身。 |
| [Name](../../aspose.email/attachment/name/) { get; set; } | 获取或设置附件的文件名。 |
| [NameEncoding](../../aspose.email/attachment/nameencoding/) { get; set; } | 获取或设置在头部中用于附件文件名的编码。 |
| [PreferredTextEncoding](../../aspose.email/attachment/preferredtextencoding/) { get; set; } | 获取或设置在未指定其他编码时用于附件文本的编码。 |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | 获取或设置内容的传输编码方式，例如 Base64 或 quoted-printable。 |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | 获取在应用程序运行期间保持不变的该部分标识符。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [CreateAttachmentFromString](../../aspose.email/attachment/createattachmentfromstring/#createattachmentfromstring)(string, ContentType) | 使用指定的内容类型从字符串创建附件。 |
| static [CreateAttachmentFromString](../../aspose.email/attachment/createattachmentfromstring/#createattachmentfromstring_1)(string, string) | 从字符串创建文本附件。 |
| static [CreateAttachmentFromString](../../aspose.email/attachment/createattachmentfromstring/#createattachmentfromstring_2)(string, string, Encoding, string) | 使用指定的编码和媒体类型从字符串创建附件。 |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | 释放该部分使用的资源，包括其内容流。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | 将该部分的解码内容保存到流中。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | 将该部分的解码内容保存到文件中。 |

## 备注

使用 [`CreateAttachmentFromString`](./createattachmentfromstring/) 从字符串内容创建附件。将附件添加到 [`Attachments`](../mailmessage/attachments/) 以将它们包含在消息中。

## 示例

以下示例展示了如何在 MailMessage 中添加和移除 Attachment。

[C#]

```csharp
// 创建 MailMessage 类的实例
var eml = new MailMessage {From = "sender@sender.com", To = "receiver@gmail.com"};

// 加载附件
var attachment = new Attachment("1.txt");
eml.Attachments.Add(attachment);

// 从您的 MailMessage 中移除附件
eml.Attachments.Remove(attachment);
```

[Visual Basic]

```csharp
' Create an instance of MailMessage class
Dim eml = New MailMessage With {
  .From = "sender@sender.com",
			.[To] = "receiver@gmail.com"
		}

' Load an attachment
Dim attachment = New Attachment("1.txt")
eml.Attachments.Add(attachment)

' Remove attachment from your MailMessage
eml.Attachments.Remove(attachment)
```

### 另请参见

* class [AttachmentBase](../attachmentbase/)
* interface [IAttachment](../iattachment/)
* interface [IPreferredTextEncodingProvider](../ipreferredtextencodingprovider/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


