---
title: "类 ReferenceAttachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.ReferenceAttachment 类。一个附件，它是指向云存储（如 OneDrive）中某文件的链接，而不是文件本身。"
type: docs
weight: 18890
url: /zh/net/aspose.email/referenceattachment/
---
## ReferenceAttachment class

附件是指向云存储（如 OneDrive）中文件的链接，而不是文件本身。

```csharp
public class ReferenceAttachment : Attachment
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ReferenceAttachment](referenceattachment/#constructor)() | 初始化 `ReferenceAttachment` 的新实例。 |
| [ReferenceAttachment](referenceattachment/#constructor_1)(string) | 使用文件的 URL 初始化 `ReferenceAttachment` 类的新实例。 |
| [ReferenceAttachment](referenceattachment/#constructor_2)(Uri) | 使用文件的 URL 初始化 `ReferenceAttachment` 类的新实例。 |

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
| [PermissionType](../../aspose.email/referenceattachment/permissiontype/) { get; set; } | 获取或设置谁可以查看或编辑该链接文件。 |
| [PreferredTextEncoding](../../aspose.email/attachment/preferredtextencoding/) { get; set; } | 获取或设置在未指定其他编码时用于附件文本的编码。 |
| [ProviderType](../../aspose.email/referenceattachment/providertype/) { get; set; } | 获取或设置保存该文件的云存储服务。 |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | 获取或设置内容的传输编码方式，例如 Base64 或 quoted-printable。 |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | 获取在应用程序运行期间保持不变的该部分标识符。 |
| [Uri](../../aspose.email/referenceattachment/uri/) { get; set; } | 获取或设置文件的 URL。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | 释放该部分使用的资源，包括其内容流。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | 将该部分的解码内容保存到流中。 |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | 将该部分的解码内容保存到文件中。 |

### 另请参见

* class [Attachment](../attachment/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


