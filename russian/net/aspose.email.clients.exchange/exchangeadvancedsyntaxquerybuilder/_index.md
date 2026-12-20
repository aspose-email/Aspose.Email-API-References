---
title: "Класс ExchangeAdvancedSyntaxQueryBuilder"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Exchange.ExchangeAdvancedSyntaxQueryBuilder класс. Представляет построитель выражения поиска, основанный на Advanced Query Syntax (AQS), используемом протоколом Exchange. AQS является альтернативой поисковым фильтрам для выражения критериев поиска"
type: docs
weight: 1770
url: /ru/net/aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/
---
## ExchangeAdvancedSyntaxQueryBuilder class

Представляет построитель поискового выражения, основанного на Advanced Query Syntax (AQS), используемого протоколом Exchange. AQS является альтернативой поисковым фильтрам для выражения критериев поиска.

```csharp
public sealed class ExchangeAdvancedSyntaxQueryBuilder : MailQueryBuilder
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ExchangeAdvancedSyntaxQueryBuilder](exchangeadvancedsyntaxquerybuilder/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachment](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/attachment/) { get; } | Получает поле, позволяющее находить элементы с указанным именем вложения. |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [Category](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/category/) { get; } |  |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | Получает кодировку по умолчанию (charset) для построителя запросов |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [HasAttachment](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/hasattachment/) { get; } |  |
| [Importance](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/importance/) { get; } |  |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [Isflagged](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/isflagged/) { get; } |  |
| [IsRead](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/isread/) { get; } |  |
| [Kind](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/kind/) { get; } |  |
| [Participants](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/participants/) { get; } |  |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | Получает поле, позволяющее находить сообщения по дате отправки. |
| [Size](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/size/) { get; } |  |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле TO структуры конверта. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetQuery](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/getquery/#getquery)() | Получает запрос. (2 метода) |
| [Or](../../aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/or/#or)(MailQuery, MailQuery) | Ищет сообщения, соответствующие любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR). (2 метода) |

### См. также

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


