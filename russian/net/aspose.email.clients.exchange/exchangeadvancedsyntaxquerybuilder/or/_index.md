---
title: "ExchangeAdvancedSyntaxQueryBuilder.Or"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeAdvancedSyntaxQueryBuilder. Поиск сообщений, соответствующих любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями OR"
type: docs
weight: 120
url: /ru/net/aspose.email.clients.exchange/exchangeadvancedsyntaxquerybuilder/or/
---
## ExchangeAdvancedSyntaxQueryBuilder.Or method

Ищет сообщения, соответствующие любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR).

```csharp
public MailQuery Or(MailQuery query1, MailQuery query2)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| query1 | MailQuery | Запрос1. |
| query2 | MailQuery | Запрос2. |

### Возвращаемое значение

[`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query (one searching criterion).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | query1 или query2 |

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ExchangeAdvancedSyntaxQueryBuilder](../)
* namespace [Aspose.Email.Clients.Exchange](../../exchangeadvancedsyntaxquerybuilder/)
* assembly [Aspose.Email](../../../)


