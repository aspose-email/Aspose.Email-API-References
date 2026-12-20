---
title: "类 GraphQueryBuilder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.GraphQueryBuilder 类。表示基于 MS Graph 协议使用的搜索过滤器构建搜索表达式的构建器。"
type: docs
weight: 14640
url: /zh/net/aspose.email.clients.graph/graphquerybuilder/
---
## GraphQueryBuilder class

表示基于搜索过滤器的搜索表达式构建器，该构建器由 MS Graph 协议使用。

```csharp
public class GraphQueryBuilder : MailQueryBuilder
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [GraphQueryBuilder](graphquerybuilder/)() | 初始化 `GraphQueryBuilder` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | 获取字段，以便在信封结构的 BCC 字段中查找包含指定字符串的消息。 |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | 获取字段，以便在消息正文中查找包含指定字符串的消息。 |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | 获取字段，以便在信封结构的 CC 字段中查找包含指定字符串的消息。 |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | 获取查询构建器的默认编码（字符集）。 |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的邮件的字段。 |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | 获取允许按内部日期查找邮件的字段。 |
| [IsRead](../../aspose.email.clients.graph/graphquerybuilder/isread/) { get; } | 获取用于查找未读项的字段。 |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | 获取允许按发送日期查找邮件的字段。 |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的邮件的字段。 |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | 获取允许在邮件的标题（subject、from、to、cc）和正文中查找包含指定字符串的邮件的字段。 |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | 获取允许在信封结构的 TO 字段中查找包含指定字符串的邮件的字段。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | 获取查询。 |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | 搜索匹配任一搜索键的邮件。提供两个表达式之间的析取（OR）。 |

### 另请参见

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


