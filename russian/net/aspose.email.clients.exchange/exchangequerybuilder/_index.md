---
title: "Класс ExchangeQueryBuilder"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Exchange.ExchangeQueryBuilder класс. Представляет построитель выражения поиска, основанный на поисковых фильтрах, используемых протоколом Exchange"
type: docs
weight: 2040
url: /ru/net/aspose.email.clients.exchange/exchangequerybuilder/
---
## ExchangeQueryBuilder class

Представляет построитель поискового выражения на основе поисковых фильтров, используемых протоколом Exchange.

```csharp
public sealed class ExchangeQueryBuilder : MailQueryBuilder
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ExchangeQueryBuilder](exchangequerybuilder/)() | Инициализирует новый экземпляр класса `ExchangeQueryBuilder`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Appointment](../../aspose.email.clients.exchange/exchangequerybuilder/appointment/) { get; } | Получает объект со свойствами встречи для создания запроса |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [Contact](../../aspose.email.clients.exchange/exchangequerybuilder/contact/) { get; } | Получает объект со свойствами контакта для создания запроса |
| [ContentClass](../../aspose.email.clients.exchange/exchangequerybuilder/contentclass/) { get; } | Получает элементы с указанным классом содержимого. |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | Получает кодировку по умолчанию (charset) для построителя запросов |
| [ExtendedProperties](../../aspose.email.clients.exchange/exchangequerybuilder/extendedproperties/) { get; } | Получает словарь с парами дескрипторов свойств и поля сравнения для поиска по расширенным свойствам. |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [ItemSize](../../aspose.email.clients.exchange/exchangequerybuilder/itemsize/) { get; } | Получает поле, позволяющее находить элементы с указанным размером. |
| [MessageId](../../aspose.email.clients.exchange/exchangequerybuilder/messageid/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле MessageId структуры конверта. |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | Получает поле, позволяющее находить сообщения по дате отправки. |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [TaskStatus](../../aspose.email.clients.exchange/exchangequerybuilder/taskstatus/) { get; } | Получает поле, позволяющее находить задачи, содержащие указанный статус. Совместимость сервера: Exchange 2010 и выше. |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле TO структуры конверта. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | Получает запрос. |
| [HasFlags](../../aspose.email.clients.exchange/exchangequerybuilder/hasflags/)(ExchangeMessageFlag) | Ищет сообщения с указанными флагами. |
| [HasNoFlags](../../aspose.email.clients.exchange/exchangequerybuilder/hasnoflags/)(ExchangeMessageFlag) | Ищет сообщения с неуказанными флагами. |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | Ищет сообщения, соответствующие любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR). |

### См. также

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


