---
title: "IDeliveryServiceClient.SendAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IDeliveryServiceClient. Отправляет электронную почту асинхронно"
type: docs
weight: 30
url: /ru/net/aspose.email.clients.deliveryservice/ideliveryserviceclient/sendasync/
---
## IDeliveryServiceClient.SendAsync method

Отправляет email асинхронно

```csharp
public Task<DeliveryServiceResponse<MailMessage>> SendAsync(MailMessage message, 
    List<string> tags = null, CancellationToken? token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Объект MailMessage, представляющий электронное письмо. |
| теги | List`1 |  |
| token | Nullable`1 |  |

### См. также

* class [DeliveryServiceResponse&lt;T&gt;](../../deliveryserviceresponse-1/)
* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IDeliveryServiceClient](../)
* namespace [Aspose.Email.Clients.DeliveryService](../../ideliveryserviceclient/)
* assembly [Aspose.Email](../../../)


