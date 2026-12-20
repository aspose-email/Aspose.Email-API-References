---
title: "Интерфейс IDeliveryServiceClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Clients.DeliveryService.IDeliveryServiceClient. Представляет контракт для DeliveryServiceClient."
type: docs
weight: 1550
url: /ru/net/aspose.email.clients.deliveryservice/ideliveryserviceclient/
---
## IDeliveryServiceClient interface

Представляет контракт для DeliveryServiceClient

```csharp
public interface IDeliveryServiceClient : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/endpoint/) { get; set; } | Получает или задает конечную точку DeliveryService. Если не указано, по умолчанию используется https://api.mailgun.net для MailGunClient и https://api.sendgrid.com для SendGridClient. |

## Методы

| Имя | Описание |
| --- | --- |
| [Send](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/send/)(MailMessage, List&lt;string&gt;, CancellationToken?) | Отправляет email синхронно |
| [SendAsync](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/sendasync/)(MailMessage, List&lt;string&gt;, CancellationToken?) | Отправляет email асинхронно |

### См. также

* namespace [Aspose.Email.Clients.DeliveryService](../../aspose.email.clients.deliveryservice/)
* assembly [Aspose.Email](../../)


