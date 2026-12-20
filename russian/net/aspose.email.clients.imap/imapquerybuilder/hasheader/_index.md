---
title: "ImapQueryBuilder.HasHeader"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapQueryBuilder. Ищет сообщения, у которых есть заголовок с указанным именем поля и который содержит заданную строку в тексте заголовка после двоеточия. Если строка для поиска имеет нулевой длины, это соответствует всем сообщениям, у которых есть строка заголовка с указанным именем поля, независимо от содержимого."
type: docs
weight: 80
url: /ru/net/aspose.email.clients.imap/imapquerybuilder/hasheader/
---
## ImapQueryBuilder.HasHeader method

Ищет сообщения, у которых есть заголовок с указанным именем поля и который содержит указанную строку в тексте заголовка (то, что идет после двоеточия). Если строка для поиска имеет нулевую длину, это соответствует всем сообщениям, у которых есть строка заголовка с указанным именем поля, независимо от содержимого.

```csharp
public MailQuery HasHeader(string fieldName, string fieldValue)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName | String | Имя поля. |
| fieldValue | String | Значение поля. |

### Возвращаемое значение

[`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query (one searching criteria).

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapQueryBuilder](../)
* namespace [Aspose.Email.Clients.Imap](../../imapquerybuilder/)
* assembly [Aspose.Email](../../../)


