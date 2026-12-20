---
title: "Attachment"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 130
url: /zh/python-net/aspose.email/attachment/
---

## Attachment class

表示电子邮件附件。

Attachment 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| Attachment(file_name) | 初始化 Attachment 类的新实例 |
| Attachment(file_name, media_type) | 初始化 Attachment 类的新实例 |
| Attachment(file_name, content_type) | 初始化 Attachment 类的新实例 |
| Attachment(content_stream, name) | 初始化 Attachment 类的新实例 |
| Attachment(content_stream, name, media_type) | 初始化 Attachment 类的新实例 |
| Attachment(content_stream, content_type) | 初始化 Attachment 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| content_stream | 获取或设置内容流。 |
| content_id | 获取或设置内容 ID。 |
| headers | 获取附件的标头集合。 |
| content_type | 获取或设置内容的类型。 |
| transfer_encoding | 获取或设置传输编码。 |
| is_tnef | 获取一个值，指示附件是否为 TNEF 格式的消息。 |
| is_embedded_message | 获取一个值，指示附件是否为嵌入式消息。 |
| name | 获取或设置附件名称 |
| name_encoding | 获取或设置附件名称的编码 |
| content_disposition | 获取 Content-Disposition 标头 |
| is_uri | 获取一个值，指示附件是否为 URI 附件。 |
| preferred_text_encoding | 获取或设置首选的文本编码 |
## 方法
| 名称 | 描述 |
| :- | :- |
| save(stream) |  |
| save(file_name) |  |
| create_attachment_from_string(content, name) |  |
| create_attachment_from_string(content, name, content_encoding, media_type) |  |
| create_attachment_from_string(content, content_type) |  |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

