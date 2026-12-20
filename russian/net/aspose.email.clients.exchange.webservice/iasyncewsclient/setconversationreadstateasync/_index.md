---
title: "IAsyncEwsClient.SetConversationReadStateAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Устанавливает состояние прочтения элементов разговора, находящихся в указанной папке, в заданное значение"
type: docs
weight: 620
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/setconversationreadstateasync/
---
## IAsyncEwsClient.SetConversationReadStateAsync method

Устанавливает состояние прочтения элементов беседы, находящихся в указанной папке, в указанное значение

```csharp
public Task SetConversationReadStateAsync(string conversationId, bool isRead = true, 
    string contextFolderId = null, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для изменения |
| isRead | Boolean | Флаг, позволяющий установить состояние прочтения элементов в беседе. |
| contextFolderId | String | Идентификатор папки, в которой находятся элементы беседы. Примечание: Если он установлен в `null` (или `empty`), все элементы беседы будут скопированы |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


