---
title: "ImapQueryBuilder"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 260
url: /zh/python-net/aspose.email.clients.imap/imapquerybuilder/
---

## ImapQueryBuilder class

表示搜索表达式的构建器<br/>            该构建器用于 IMAP 协议。

ImapQueryBuilder 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| ImapQueryBuilder(default_encoding) | 初始化 ImapQueryBuilder 类的新实例 |
| ImapQueryBuilder() | 初始化 [ImapQueryBuilder](/email/python-net/aspose.email.clients.imap/imapquerybuilder/) 类的新实例。 |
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
| message_size | 获取具有指定大小的消息。 |
| unique_id | 唯一标识符 |
| e_search_parameters | 获取或设置 ESEARCH 参数<br/>            仅当服务器支持 ESEARCH 扩展时此方法才有效。 <br/>            请阅读更多 https://tools.ietf.org/html/rfc4315 |
| mod_seq | 修改序列 |
## 方法
| 名称 | 描述 |
| :- | :- |
| either(query1, query2) |  |
| get_query() |  |
| has_flags(flags) |  |
| has_no_flags(flags) |  |
| has_header(field_name, field_value) |  |
| custom_search(field_value) |  |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

