---
title: "Aspose::Email::EmlSaveOptions 类"
linktitle: "EmlSaveOptions"
articleTitle: "EmlSaveOptions"
second_title: "Aspose.Email for C++"
description: "允许在将 MailMessage 保存为 Eml 和 Emlx 格式时指定其他选项。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/emlsaveoptions/
---

## EmlSaveOptions class

**Inherits:** Aspose::Email::SaveOptions

允许在将 MailMessage 保存为 Eml 和 Emlx 格式时指定其他选项。

以下示例展示了如何加载并保存 EML 消息，同时保留嵌入的消息格式。

```csharp
MailMessage mailMessage = MailMessage.Load("source.eml");
// 以保留嵌入消息格式的方式保存为 eml
EmlSaveOptions emlSaveOptions = new EmlSaveOptions(MailMessageSaveType.EmlFormat)
{
     PreserveEmbeddedMessageFormat = true
};
    mailMessage.Save("target.eml", emlSaveOptions);
```

```vb
Dim mailMessage As MailMessage = MailMessage.Load("source.eml")
 
' Save as eml with preserved embedded message format
Dim emlSaveOptions As EmlSaveOptions = New EmlSaveOptions(MailMessageSaveType.EmlFormat) With {
   .PreserveEmbeddedMessageFormat = True
   }
        }
mailMessage.Save("target.eml", emlSaveOptions)
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [EmlSaveOptions](./emlsaveoptions/) | 初始化此类的新实例，可用于将 MailMessage 保存为 Eml 和 Emlx 格式。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_BoundariesTemplate](./get_boundariestemplate/) | 获取消息的边界模板。默认值为 null。 |
| [get_CheckBodyContentEncoding](./get_checkbodycontentencoding/) | 定义保存时是否需要检查消息正文内容编码。默认值为 false。 |
| [get_FileCompatibilityMode](./get_filecompatibilitymode/) | 定义在保存消息时必须进行的内部转换。默认值为 FileCompatibilityMode.None。 |
| [get_PreserveEmbeddedMessageFormat](./get_preserveembeddedmessageformat/) | 获取一个值，指示在转换为 MailMessage 时是否需要保留嵌入消息的 MSG 格式。默认值为 false。 |
| [get_PreserveSignedContent](./get_preservesignedcontent/) | 获取一个值，指示是否需要在不更改内容的情况下保存已签名的消息，以提供正确的数字签名结构。默认值为 false。 |
| [set_BoundariesTemplate](./set_boundariestemplate/) | 设置消息的边界模板。默认值为 null。 |
| [set_CheckBodyContentEncoding](./set_checkbodycontentencoding/) | 定义保存时是否需要检查消息正文内容编码。默认值为 false。 |
| [set_FileCompatibilityMode](./set_filecompatibilitymode/) | 定义在保存消息时必须进行的内部转换。默认值为 FileCompatibilityMode.None。 |
| [set_PreserveEmbeddedMessageFormat](./set_preserveembeddedmessageformat/) | 设置一个值，指示在转换为 MailMessage 时是否需要保留嵌入消息的 MSG 格式。默认值为 false。 |
| [set_PreserveSignedContent](./set_preservesignedcontent/) | 设置一个值，指示是否需要在不更改内容的情况下保存已签名的消息，以提供正确的数字签名结构。默认值为 false。 |

