---
title: "IAsyncEwsClient.MoveConversationItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient method. Перемещает элементы беседы, находящиеся в указанной папке, в указанную целевую папку"
type: docs
weight: 560
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/moveconversationitemsasync/
---
## IAsyncEwsClient.MoveConversationItemsAsync method

Перемещает элементы беседы, находящиеся в указанной папке, в указанную целевую папку

```csharp
public Task MoveConversationItemsAsync(string conversationId, string destinationFolderId, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для перемещения |
| destinationFolderId | String | Идентификатор папки, в которую перемещаются элементы |
| contextFolderId | String | Идентификатор папки, из которой перемещаются элементы беседы. Примечание: Если он установлен в `null` (или `empty`), все элементы беседы будут перемещены |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* является `null` или `empty` |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


