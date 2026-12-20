---
title: "IEWSClient.FindConversations"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Находит беседы в указанной папке"
type: docs
weight: 840
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/findconversations/
---
## IEWSClient.FindConversations method

Находит беседы в указанной папке

```csharp
public ExchangeConversation[] FindConversations(string folderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | String | Идентификатор папки, в которой осуществляется поиск |

### Возвращаемое значение

Массив найденных [`ExchangeConversation`](../../exchangeconversation/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderId* равно `null` или `empty` |

### См. также

* class [ExchangeConversation](../../exchangeconversation/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


