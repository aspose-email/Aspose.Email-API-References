---
title: "类 ExchangeAdvancedSyntaxMailQuery"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.ExchangeAdvancedSyntaxMailQuery 类。表示用于匹配邮箱中多个消息属性的搜索条件。实现了由 EWS 使用的高级查询语法（AQS）搜索。AQS 在 https//docs.microsoft.com/exchange/clientdeveloper/exchangewebservices/howtoperformanaqssearchbyusingewsinexchange 中有描述。"
type: docs
weight: 1760
url: /zh/net/aspose.email.clients.exchange/exchangeadvancedsyntaxmailquery/
---
## ExchangeAdvancedSyntaxMailQuery class

表示用于匹配邮箱中多个邮件属性的搜索条件。实现了 EWS 使用的高级查询语法（AQS）搜索。AQS 的描述位于 https://docs.microsoft.com/exchange/client-developer/exchange-web-services/how-to-perform-an-aqs-search-by-using-ews-in-exchange。

```csharp
public class ExchangeAdvancedSyntaxMailQuery : MailQuery
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ExchangeAdvancedSyntaxMailQuery](exchangeadvancedsyntaxmailquery/)(string) | 初始化 `ExchangeAdvancedSyntaxMailQuery` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [OrderByString](../../aspose.email.tools.search/mailquery/orderbystring/) { get; } | 排序查询字符串。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Equals](../../aspose.email.tools.search/mailquery/equals/)(MailQuery) | 指示当前对象是否等于同类型的另一个对象。 |
| override [Equals](../../aspose.email.tools.search/mailquery/equals/)(object) | 确定指定的 Object 是否等于此实例。 |
| override [GetHashCode](../../aspose.email.tools.search/mailquery/gethashcode/)() | 返回此实例的哈希码。 |
| [GetSchema](../../aspose.email.tools.search/mailquery/getschema/)() | 此方法已保留，不应使用。在实现 IXmlSerializable 接口时，您应从此方法返回 null（Visual Basic 中为 Nothing），如果需要指定自定义模式，则应将 XmlSchemaProviderAttribute 应用于该类。 |
| override [ReadXml](../../aspose.email.clients.exchange/exchangeadvancedsyntaxmailquery/readxml/)(XmlReader) | 从其 XML 表示生成对象。未对 ExchangeAdvancedMailQuery 类实现。 |
| override [ToString](../../aspose.email.clients.exchange/exchangeadvancedsyntaxmailquery/tostring/)() | 返回表示此实例的字符串。 |
| override [WriteXml](../../aspose.email.clients.exchange/exchangeadvancedsyntaxmailquery/writexml/)(XmlWriter) | 将对象转换为其 XML 表示。未对 ExchangeAdvancedMailQuery 类实现。 |

### 另请参见

* class [MailQuery](../../aspose.email.tools.search/mailquery/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


