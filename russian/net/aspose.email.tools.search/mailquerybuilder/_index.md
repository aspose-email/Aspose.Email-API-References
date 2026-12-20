---
title: "Класс MailQueryBuilder"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Search.MailQueryBuilder. Представляет построитель поискового выражения."
type: docs
weight: 19910
url: /ru/net/aspose.email.tools.search/mailquerybuilder/
---
## MailQueryBuilder class

Представляет построитель поискового выражения.

```csharp
public class MailQueryBuilder
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailQueryBuilder](mailquerybuilder/#constructor)() | Инициализирует новый экземпляр класса `MailQueryBuilder`. |
| [MailQueryBuilder](mailquerybuilder/#constructor_1)(Encoding) | Инициализирует новый экземпляр класса `MailQueryBuilder`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | Получает кодировку по умолчанию (charset) для построителя запросов |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | Получает поле, позволяющее находить сообщения по дате отправки. |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле TO структуры конверта. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | Получает запрос. |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | Ищет сообщения, соответствующие любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR). |

## Замечания

Примечание: По умолчанию результат — пересечение (функция AND) всех сообщений, соответствующих этим ключам. Чтобы объединить ключи функцией OR, пожалуйста, используйте метод Or() этого класса.

### См. также

* namespace [Aspose.Email.Tools.Search](../../aspose.email.tools.search/)
* assembly [Aspose.Email](../../)


