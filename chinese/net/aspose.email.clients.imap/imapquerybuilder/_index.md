---
title: "类 ImapQueryBuilder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapQueryBuilder 类。表示 IMAP 协议使用的搜索表达式构建器"
type: docs
weight: 15270
url: /zh/net/aspose.email.clients.imap/imapquerybuilder/
---
## ImapQueryBuilder class

表示用于 IMAP 协议的搜索表达式构建器。

```csharp
public sealed class ImapQueryBuilder : MailQueryBuilder
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ImapQueryBuilder](imapquerybuilder/#constructor)() | 初始化 `ImapQueryBuilder` 类的新实例。 |
| [ImapQueryBuilder](imapquerybuilder/#constructor_1)(Encoding) | 初始化 `ImapQueryBuilder` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | 获取字段，以便在信封结构的 BCC 字段中查找包含指定字符串的消息。 |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | 获取字段，以便在消息正文中查找包含指定字符串的消息。 |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | 获取字段，以便在信封结构的 CC 字段中查找包含指定字符串的消息。 |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | 获取查询构建器的默认编码（字符集）。 |
| [ESearchParameters](../../aspose.email.clients.imap/imapquerybuilder/esearchparameters/) { get; set; } | 获取或设置 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的邮件的字段。 |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | 获取允许按内部日期查找邮件的字段。 |
| [MessageSize](../../aspose.email.clients.imap/imapquerybuilder/messagesize/) { get; } | 获取具有指定大小的消息。 |
| [ModSeq](../../aspose.email.clients.imap/imapquerybuilder/modseq/) { get; } | 修改序列 |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | 获取允许按发送日期查找邮件的字段。 |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的邮件的字段。 |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | 获取允许在邮件的标题（subject、from、to、cc）和正文中查找包含指定字符串的邮件的字段。 |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | 获取允许在信封结构的 TO 字段中查找包含指定字符串的邮件的字段。 |
| [UniqueId](../../aspose.email.clients.imap/imapquerybuilder/uniqueid/) { get; } | 唯一标识符 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CustomSearch](../../aspose.email.clients.imap/imapquerybuilder/customsearch/)(string) | 根据扩展的服务器搜索语法搜索消息。 |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | 获取查询。 |
| [HasFlags](../../aspose.email.clients.imap/imapquerybuilder/hasflags/)(ImapMessageFlags) | 使用指定标志搜索消息。 |
| [HasHeader](../../aspose.email.clients.imap/imapquerybuilder/hasheader/)(string, string) | 搜索具有指定字段名的标题且标题文本（冒号后面的内容）中包含指定字符串的消息。如果搜索字符串长度为零，则匹配所有具有该字段名标题行的消息，而不考虑其内容。 |
| [HasNoFlags](../../aspose.email.clients.imap/imapquerybuilder/hasnoflags/)(ImapMessageFlags) | 使用未指定的标志搜索消息。 |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | 搜索匹配任一搜索键的邮件。提供两个表达式之间的析取（OR）。 |

### 另请参见

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


