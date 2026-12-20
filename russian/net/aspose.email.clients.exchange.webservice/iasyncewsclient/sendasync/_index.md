---
title: "IAsyncEwsClient.SendAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Отправляет сообщение"
type: docs
weight: 610
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/sendasync/
---
## IAsyncEwsClient.SendAsync method

Отправляет сообщение.

```csharp
public Task SendAsync(MailMessage message, FollowUpOptions messageOptions = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Сообщение. |
| messageOptions | FollowUpOptions | Объект [`FollowUpOptions`](../../../aspose.email.mapi/followupoptions/), который представляет дополнительные параметры для использования флагов последующего действия и кнопок голосования. |
| cancellationToken | CancellationToken | Токен отмены. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [FollowUpOptions](../../../aspose.email.mapi/followupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


