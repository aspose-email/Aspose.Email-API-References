---
title: "IAsyncEwsClient.FindConversationsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient метод. Находит беседы в указанной папке"
type: docs
weight: 290
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/findconversationsasync/
---
## IAsyncEwsClient.FindConversationsAsync method

Находит беседы в указанной папке

```csharp
public Task<ExchangeConversation[]> FindConversationsAsync(string folderId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderId | String | Идентификатор папки, в которой осуществляется поиск |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Массив найденных [`ExchangeConversation`](../../exchangeconversation/)

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderId* равно `null` или `empty` |

### См. также

* class [ExchangeConversation](../../exchangeconversation/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


