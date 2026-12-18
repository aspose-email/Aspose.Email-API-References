---
title: "Aspose::Email::Attachment 类"
linktitle: "附件"
articleTitle: "附件"
second_title: "Aspose.Email for C++"
description: "表示电子邮件附件。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/attachment/
---

## Attachment class

**Inherits:** Aspose::Email::AttachmentBase, Aspose::Email::IPreferredTextEncodingProvider

表示电子邮件附件。

以下示例展示了如何在 MailMessage 中添加和移除附件。

```csharp
// 创建 MailMessage 类的实例
var eml = new MailMessage {From = "sender@sender.com", To = "receiver@gmail.com"};
 
// 加载附件
var attachment = new Attachment("1.txt");
eml.Attachments.Add(attachment);
 
// 从您的 MailMessage 中移除附件
eml.Attachments.Remove(attachment);
```

```vb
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

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Attachment (9 overloads)](./attachment/) | 初始化 Attachment 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clone](./clone/) |  |
| [ConvertToMapiAttachment](./converttomapiattachment/) | 实现 Aspose::Email::AttachmentBase。 |
| [CreateAttachmentFromString (3 overloads)](./createattachmentfromstring/) | 从字符串创建附件。 |
| [CreateName](./createname/) |  |
| [get_ContentDisposition](./get_contentdisposition/) | 获取 Content-Disposition 头部 |
| [get_CreatedName](./get_createdname/) | 当附件为 message/rfc822 时，从主题创建名称。 |
| [get_Id](./get_id/) | 对象标识符 |
| [get_IsEmbeddedMessage](./get_isembeddedmessage/) | 获取一个值，指示附件是否为嵌入式消息。 |
| [get_IsTnef](./get_istnef/) | 获取一个值，指示附件是否为 TNEF 格式的消息。 |
| [get_IsUri](./get_isuri/) | 获取一个值，指示附件是否为 URI 附件。 |
| [get_Name](./get_name/) | 获取附件名称 |
| [get_NameEncoding](./get_nameencoding/) | 获取附件名称的编码 |
| [get_PreferredTextEncoding](./get_preferredtextencoding/) | 获取首选文本编码 |
| [get_UniqueId](./get_uniqueid/) | 获取附件的唯一标识符，该标识符在每次应用程序运行时保持不变。 |
| [set_CreatedName](./set_createdname/) | 当附件为 message/rfc822 时，从主题创建名称。 |
| [set_Name](./set_name/) | 设置附件名称 |
| [set_NameEncoding](./set_nameencoding/) | 设置附件名称的编码 |
| [set_PreferredTextEncoding](./set_preferredtextencoding/) | 设置首选文本编码 |
| [ToCalendarAttachmentProperty](./tocalendarattachmentproperty/) |  |
| [CollectionNum](./collectionnum/) |  |
| [isUri](./isuri/) |  |

