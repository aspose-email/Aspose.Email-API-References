---
title: "IAsyncEwsClient.CopyConversationItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Копирует элементы беседы, находящиеся в указанной папке, в указанную целевую папку"
type: docs
weight: 70
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/copyconversationitemsasync/
---
## IAsyncEwsClient.CopyConversationItemsAsync method

Копирует элементы беседы, находящиеся в указанной папке, в указанную целевую папку

```csharp
public Task CopyConversationItemsAsync(string conversationId, string destinationFolderId, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для копирования |
| destinationFolderId | String | Идентификатор папки, в которую копируются элементы |
| contextFolderId | String | Идентификатор папки, в которой находятся элементы беседы. Примечание: Если он установлен в `null` (или `empty`), все элементы беседы будут скопированы |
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


