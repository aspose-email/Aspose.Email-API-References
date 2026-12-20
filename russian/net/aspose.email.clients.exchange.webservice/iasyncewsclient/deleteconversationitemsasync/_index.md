---
title: "IAsyncEwsClient.DeleteConversationItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient метод. Удаляет элементы беседы, которые находятся в указанной папке"
type: docs
weight: 150
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/deleteconversationitemsasync/
---
## IAsyncEwsClient.DeleteConversationItemsAsync method

Удаляет элементы разговора, которые находятся в указанной папке

```csharp
public Task DeleteConversationItemsAsync(string conversationId, string contextFolderId = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор разговора для удаления |
| contextFolderId | String | Идентификатор папки, в которой удаляются элементы беседы. Примечание: если он установлен в null (или пустой), все элементы беседы будут удалены |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


