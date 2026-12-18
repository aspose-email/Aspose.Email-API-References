---
title: "Aspose::Email::MhtSaveOptions 类"
linktitle: "MhtSaveOptions"
articleTitle: "MhtSaveOptions"
second_title: "Aspose.Email for C++"
description: "允许在将 MailMessage 保存为 Mhtml 格式时指定额外选项。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/mhtsaveoptions/
---

## MhtSaveOptions class

**Inherits:** Aspose::Email::HeadersFormattingOptions

允许在将 MailMessage 保存为 Mhtml 格式时指定额外选项。

以下示例展示了如何将 MailMessage 保存为 MHTML。

```csharp
var eml = MailMessage.Load("Message.eml");
eml.Save("target.mthml", SaveOptions.DefaultMhtml);
```

```vb
Dim eml = MailMessage.Load("Message.eml")
eml.Save("target.mthml", SaveOptions.DefaultMhtml)
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MhtSaveOptions](./mhtsaveoptions/) | 初始化此类的新实例，可用于以 Mhtml 格式保存 MailMessage。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_CheckBodyContentEncoding](./get_checkbodycontentencoding/) | 定义保存时是否需要检查消息正文内容编码。默认值为 false。 |
| [get_MhtFormatOptions](./get_mhtformatoptions/) | Defines additional options when saving in MHTML format. Default value is MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments。 |
| [get_PreserveOriginalBoundaries](./get_preserveoriginalboundaries/) | 定义在保存时是否需要保留邮件消息的原始边界。 |
| [get_PreserveOriginalDate](./get_preserveoriginaldate/) | 定义在保存时是否需要保留邮件消息的原始日期。默认值为 true。 |
| [get_SaveAllHeaders](./get_saveallheaders/) | 定义在输出 mhtml 中是否需要保存所有标头。默认值为 false。 |
| [get_SaveAttachments](./get_saveattachments/) | 获取指示是否保存附件的值。 |
| [get_SavedHeaders](./get_savedheaders/) | 获取将在已保存的 mhtml 内容中出现的标头列表。默认值为空列表。 |
| [get_SkipInlineImages](./get_skipinlineimages/) | 定义在 mhtml 保存时是否跳过图像引用。默认值为 false。 |
| [set_CheckBodyContentEncoding](./set_checkbodycontentencoding/) | 定义保存时是否需要检查消息正文内容编码。默认值为 false。 |
| [set_MhtFormatOptions](./set_mhtformatoptions/) | Defines additional options when saving in MHTML format. Default value is MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments。 |
| [set_PreserveOriginalBoundaries](./set_preserveoriginalboundaries/) | 定义在保存时是否需要保留邮件消息的原始边界。 |
| [set_PreserveOriginalDate](./set_preserveoriginaldate/) | 定义在保存时是否需要保留邮件消息的原始日期。默认值为 true。 |
| [set_SaveAllHeaders](./set_saveallheaders/) | 定义在输出 mhtml 中是否需要保存所有标头。默认值为 false。 |
| [set_SaveAttachments](./set_saveattachments/) | 设置指示是否保存附件的值。 |
| [set_SkipInlineImages](./set_skipinlineimages/) | 定义在 mhtml 保存时是否跳过图像引用。默认值为 false。 |

