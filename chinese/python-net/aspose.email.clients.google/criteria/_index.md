---
title: "Criteria"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 100
url: /zh/python-net/aspose.email.clients.google/criteria/
---

## Criteria class

消息匹配条件。

Criteria 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| Criteria() | 初始化 Criteria 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| from_address | 发件人的显示名称或电子邮件地址。 |
| to | 收件人的显示名称或电子邮件地址。包括 "to"、"cc" 和 "bcc" 头字段中的收件人。 <br/>            您可以仅使用电子邮件地址的本地部分。<br/>            例如，"example" 和 "example@" 都匹配 "example@gmail.com"。此字段不区分大小写。 |
| subject | 在消息主题中找到不区分大小写的短语。会去除前后空白并折叠相邻空格。 |
| query | 仅返回匹配指定查询的消息。支持与 Gmail 搜索框相同的查询格式。<br/>            例如，"from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread"。 |
| negated_query | 仅返回不匹配指定查询的消息。支持与 Gmail 搜索框相同的查询格式。 <br/>            例如，"from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread"。 |
| has_attachment | 消息是否包含任何附件。 |
| exclude_chats | 响应是否应排除聊天。 |
| size | 整个 RFC822 消息的大小（以字节为单位），包括所有标题和附件。 |
| size_comparison | 消息大小（字节）应如何相对于 size 字段。 |

### 另请参阅

* namespace [aspose.email.clients.google](/email/python-net/aspose.email.clients.google/)
* assembly [Aspose.Email](/email/python-net/)

