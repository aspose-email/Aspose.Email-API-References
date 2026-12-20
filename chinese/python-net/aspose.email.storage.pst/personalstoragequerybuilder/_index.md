---
title: "PersonalStorageQueryBuilder"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 110
url: /zh/python-net/aspose.email.storage.pst/personalstoragequerybuilder/
---

## PersonalStorageQueryBuilder class

表示搜索表达式的构建器<br/>            由 pst 使用。

PersonalStorageQueryBuilder 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| PersonalStorageQueryBuilder() | 初始化 [PersonalStorageQueryBuilder](/email/python-net/aspose.email.storage.pst/personalstoragequerybuilder/) 类的新实例。 |
## 属性
| 名称 | 描述 |
| :- | :- |
| to | 获取字段，以便查找在信封结构的 TO 字段中包含指定字符串的邮件。 |
| text | 获取字段，以便查找在标题（主题、发件人、收件人、抄送）和邮件正文中包含指定字符串的邮件。 |
| bcc | 获取字段，以便查找在信封结构的 BCC 字段中包含指定字符串的邮件。 |
| body | 获取字段，以便查找在邮件正文中包含指定字符串的邮件。 |
| cc | 获取允许在信封结构的 CC 字段中查找包含指定字符串的消息的字段。 |
| from_address | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的消息的字段。 |
| subject | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的消息的字段。 |
| default_encoding | 获取查询构建器的默认编码（字符集） |
| internal_date | 获取允许按内部日期查找消息的字段。 |
| sent_date | 获取允许按发送日期查找消息的字段。 |
| only_folders_created_by_user | 获取由用户创建的文件夹，即排除所有标准 IPM 文件夹。 |
| message_id | 获取允许在信封结构的 MessageId 字段中查找包含指定字符串的消息的字段。 |
| message_class | 获取具有指定消息类的消息。 |
| message_size | 搜索具有指定大小的消息。 |
| importance | 搜索具有指定重要性的消息。 |
| container_class | 获取具有指定消息类的文件夹。 |
| folder_name | 搜索具有指定显示名称的文件夹。 |
| contents_count | 搜索具有指定内容计数的文件夹。 |
| unread_contents_count | 搜索具有指定未读内容计数的文件夹。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| either(query1, query2) |  |
| get_query() |  |
| find_conversation_thread(related_message) |  |
| has_flags(flags) |  |
| has_no_flags(flags) |  |
| has_subfolders() |  |
| has_no_subfolders() |  |

### 另请参阅

* namespace [aspose.email.storage.pst](/email/python-net/aspose.email.storage.pst/)
* assembly [Aspose.Email](/email/python-net/)

