---
title: "Класс ImapQueryBuilder"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.ImapQueryBuilder. Представляет построитель поискового выражения, используемого протоколом IMAP."
type: docs
weight: 15270
url: /ru/net/aspose.email.clients.imap/imapquerybuilder/
---
## ImapQueryBuilder class

Представляет построитель поискового выражения, используемого протоколом IMAP.

```csharp
public sealed class ImapQueryBuilder : MailQueryBuilder
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ImapQueryBuilder](imapquerybuilder/#constructor)() | Инициализирует новый экземпляр класса `ImapQueryBuilder`. |
| [ImapQueryBuilder](imapquerybuilder/#constructor_1)(Encoding) | Инициализирует новый экземпляр класса `ImapQueryBuilder`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | Получает кодировку по умолчанию (charset) для построителя запросов |
| [ESearchParameters](../../aspose.email.clients.imap/imapquerybuilder/esearchparameters/) { get; set; } | Получает или задает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315 |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [MessageSize](../../aspose.email.clients.imap/imapquerybuilder/messagesize/) { get; } | Получает сообщения с указанным размером. |
| [ModSeq](../../aspose.email.clients.imap/imapquerybuilder/modseq/) { get; } | Последовательность модификаций |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | Получает поле, позволяющее находить сообщения по дате отправки. |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле TO структуры конверта. |
| [UniqueId](../../aspose.email.clients.imap/imapquerybuilder/uniqueid/) { get; } | Уникальный идентификатор |

## Методы

| Имя | Описание |
| --- | --- |
| [CustomSearch](../../aspose.email.clients.imap/imapquerybuilder/customsearch/)(string) | Ищет сообщения согласно расширенному синтаксису поиска сервера. |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | Получает запрос. |
| [HasFlags](../../aspose.email.clients.imap/imapquerybuilder/hasflags/)(ImapMessageFlags) | Ищет сообщения с указанными флагами. |
| [HasHeader](../../aspose.email.clients.imap/imapquerybuilder/hasheader/)(string, string) | Ищет сообщения, у которых есть заголовок с указанным именем поля и который содержит указанную строку в тексте заголовка (то, что идет после двоеточия). Если строка для поиска имеет нулевую длину, это соответствует всем сообщениям, у которых есть строка заголовка с указанным именем поля, независимо от содержимого. |
| [HasNoFlags](../../aspose.email.clients.imap/imapquerybuilder/hasnoflags/)(ImapMessageFlags) | Ищет сообщения с неуказанными флагами. |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | Ищет сообщения, соответствующие любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR). |

### См. также

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


