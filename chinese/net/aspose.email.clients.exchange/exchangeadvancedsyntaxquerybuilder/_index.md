---
title: "类 ExchangeAdvancedSyntaxQueryBuilder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.ExchangeAdvancedSyntaxQueryBuilder 类。表示基于 Exchange 协议使用的高级查询语法（AQS）的搜索表达式构建器。AQS 是表达搜索条件的搜索过滤器的替代方案"
type: docs
weight: 1770
url: /zh/net/aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/
---
## ExchangeAdvancedSyntaxQueryBuilder class

表示基于 Exchange 协议使用的高级查询语法 (AQS) 的搜索表达式构建器。AQS 是用于表达搜索条件的搜索过滤器的替代方案。

```csharp
public sealed class ExchangeAdvancedSyntaxQueryBuilder : MailQueryBuilder
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ExchangeAdvancedSyntaxQueryBuilder](exchangeadvancedsyntaxquerybuilder/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Attachment](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/attachment/) { get; } | 获取可用于查找具有指定附件名称的项目的字段。 |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | 获取字段，以便在信封结构的 BCC 字段中查找包含指定字符串的消息。 |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | 获取字段，以便在消息正文中查找包含指定字符串的消息。 |
| [Category](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/category/) { get; } |  |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | 获取字段，以便在信封结构的 CC 字段中查找包含指定字符串的消息。 |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | 获取查询构建器的默认编码（字符集）。 |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的邮件的字段。 |
| [HasAttachment](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/hasattachment/) { get; } |  |
| [Importance](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/importance/) { get; } |  |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | 获取允许按内部日期查找邮件的字段。 |
| [Isflagged](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/isflagged/) { get; } |  |
| [IsRead](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/isread/) { get; } |  |
| [Kind](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/kind/) { get; } |  |
| [Participants](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/participants/) { get; } |  |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | 获取允许按发送日期查找邮件的字段。 |
| [Size](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/size/) { get; } |  |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的邮件的字段。 |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | 获取允许在邮件的标题（subject、from、to、cc）和正文中查找包含指定字符串的邮件的字段。 |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | 获取允许在信封结构的 TO 字段中查找包含指定字符串的邮件的字段。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetQuery](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/getquery/#getquery)() | 获取查询。（2 种方法） |
| [Or](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/or/#or)(MailQuery, MailQuery) | 搜索匹配任一搜索键的邮件。提供两个表达式之间的析取（OR）。（2 种方法） |

### 另请参见

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


