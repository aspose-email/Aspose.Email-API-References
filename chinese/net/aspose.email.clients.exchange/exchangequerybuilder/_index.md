---
title: "类 ExchangeQueryBuilder"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.ExchangeQueryBuilder 类。表示基于 Exchange 协议使用的搜索过滤器的搜索表达式构建器"
type: docs
weight: 2040
url: /zh/net/aspose.email.clients.exchange/exchangequerybuilder/
---
## ExchangeQueryBuilder class

表示基于 Exchange 协议使用的搜索过滤器的搜索表达式构建器。

```csharp
public sealed class ExchangeQueryBuilder : MailQueryBuilder
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ExchangeQueryBuilder](exchangequerybuilder/)() | 初始化 `ExchangeQueryBuilder` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Appointment](../../aspose.email.clients.exchange/exchangequerybuilder/appointment/) { get; } | 获取包含约会属性的对象以创建查询 |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | 获取字段，以便在信封结构的 BCC 字段中查找包含指定字符串的消息。 |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | 获取字段，以便在消息正文中查找包含指定字符串的消息。 |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | 获取字段，以便在信封结构的 CC 字段中查找包含指定字符串的消息。 |
| [Contact](../../aspose.email.clients.exchange/exchangequerybuilder/contact/) { get; } | 获取包含联系人属性的对象以创建查询 |
| [ContentClass](../../aspose.email.clients.exchange/exchangequerybuilder/contentclass/) { get; } | 获取具有指定内容类的项目。 |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | 获取查询构建器的默认编码（字符集）。 |
| [ExtendedProperties](../../aspose.email.clients.exchange/exchangequerybuilder/extendedproperties/) { get; } | 获取包含属性描述符和比较字段对的字典，以通过扩展属性进行搜索。 |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | 获取允许在信封结构的 FROM 字段中查找包含指定字符串的邮件的字段。 |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | 获取允许按内部日期查找邮件的字段。 |
| [ItemSize](../../aspose.email.clients.exchange/exchangequerybuilder/itemsize/) { get; } | 获取可用于查找具有指定大小的项目的字段。 |
| [MessageId](../../aspose.email.clients.exchange/exchangequerybuilder/messageid/) { get; } | 获取可用于查找在信封结构的 MessageId 字段中包含指定字符串的邮件的字段。 |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | 获取允许按发送日期查找邮件的字段。 |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | 获取允许在信封结构的 SUBJECT 字段中查找包含指定字符串的邮件的字段。 |
| [TaskStatus](../../aspose.email.clients.exchange/exchangequerybuilder/taskstatus/) { get; } | 获取可用于查找包含指定状态的任务的字段。服务器兼容性：Exchange 2010 及更高版本 |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | 获取允许在邮件的标题（subject、from、to、cc）和正文中查找包含指定字符串的邮件的字段。 |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | 获取允许在信封结构的 TO 字段中查找包含指定字符串的邮件的字段。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | 获取查询。 |
| [HasFlags](../../aspose.email.clients.exchange/exchangequerybuilder/hasflags/)(ExchangeMessageFlag) | 使用指定标志搜索消息。 |
| [HasNoFlags](../../aspose.email.clients.exchange/exchangequerybuilder/hasnoflags/)(ExchangeMessageFlag) | 使用未指定的标志搜索消息。 |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | 搜索匹配任一搜索键的邮件。提供两个表达式之间的析取（OR）。 |

### 另请参见

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


