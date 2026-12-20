---
title: "类 AttachmentBase"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.AttachmentBase 类。附件、备用视图和链接资源的基类，是包含其内容和标头的 MIME 部分。"
type: docs
weight: 340
url: /zh/net/aspose.email/attachmentbase/
---
## AttachmentBase class

附件、备用视图和链接资源的基类：具有其内容和标头的 MIME 部分。

```csharp
public abstract class AttachmentBase : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | 获取或设置该部分的内容 ID，HTML 通过 `cid:` URL 引用它。 |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | 获取或设置保存内容的流。 |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | 获取或设置该部分的内容类型：其媒体类型、名称和字符集。 |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | 获取该部分的 MIME 头。 |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | 获取或设置内容的传输编码方式，例如 Base64 或 quoted-printable。 |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | 获取在应用程序运行期间保持不变的该部分标识符。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | 释放该部分使用的资源，包括其内容流。 |
| virtual [Save](../../aspose.email/attachmentbase/save/#save)(Stream) | 将该部分的解码内容保存到流中。 |
| virtual [Save](../../aspose.email/attachmentbase/save/#save_1)(string) | 将该部分的解码内容保存到文件中。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


