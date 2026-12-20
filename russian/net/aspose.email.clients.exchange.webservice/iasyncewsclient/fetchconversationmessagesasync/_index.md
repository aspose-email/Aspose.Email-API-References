---
title: "IAsyncEwsClient.FetchConversationMessagesAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient method. Получает указанные сообщения беседы"
type: docs
weight: 240
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchconversationmessagesasync/
---
## IAsyncEwsClient.FetchConversationMessagesAsync method

Получает указанные сообщения беседы

```csharp
public Task<MailMessageCollection> FetchConversationMessagesAsync(string conversationId, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы |
| cancellationToken | CancellationToken | Токен отмены. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


