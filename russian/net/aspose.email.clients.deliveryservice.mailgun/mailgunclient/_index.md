---
title: "Класс MailgunClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.DeliveryService.Mailgun.MailgunClient. Представляет клиент Mailgun"
type: docs
weight: 1560
url: /ru/net/aspose.email.clients.deliveryservice.mailgun/mailgunclient/
---
## MailgunClient class

Представляет клиент Mailgun

```csharp
public class MailgunClient : IDeliveryServiceClient
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailgunClient](mailgunclient/)(string, string, MailgunRegion) | Инициализирует новый экземпляр класса `MailgunClient` |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/endpoint/) { get; set; } | Получает или задает конечную точку MailgunClient. Если не указано, значение по умолчанию — "https://api.mailgun.net". |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [Send](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/send/)(MailMessage, List&lt;string&gt;, CancellationToken?) | Отправляет email синхронно |
| [SendAsync](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/sendasync/)(MailMessage, List&lt;string&gt;, CancellationToken?) | Отправляет email асинхронно |

### См. также

* interface [IDeliveryServiceClient](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/)
* namespace [Aspose.Email.Clients.DeliveryService.Mailgun](../../aspose.email.clients.deliveryservice.mailgun/)
* assembly [Aspose.Email](../../)


