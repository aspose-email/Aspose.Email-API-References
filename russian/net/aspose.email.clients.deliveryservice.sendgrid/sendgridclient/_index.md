---
title: "Класс SendGridClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.DeliveryService.SendGrid.SendGridClient. Представляет клиент SendGrid"
type: docs
weight: 1590
url: /ru/net/aspose.email.clients.deliveryservice.sendgrid/sendgridclient/
---
## SendGridClient class

Представляет клиент SendGrid

```csharp
public class SendGridClient : IDeliveryServiceClient
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SendGridClient](sendgridclient/)(string, bool, SendGridRegion) | Инициализирует новый экземпляр класса `SendGridClient` |

## Свойства

| Имя | Описание |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/endpoint/) { get; set; } | Получает или задает конечную точку SendGridClient. Если не указано, по умолчанию используется "https://api.sendgrid.com". |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [Send](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/send/)(MailMessage, List&lt;string&gt;, CancellationToken?) | Отправляет email синхронно |
| [SendAsync](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/sendasync/)(MailMessage, List&lt;string&gt;, CancellationToken?) | Отправляет email асинхронно |

### См. также

* interface [IDeliveryServiceClient](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/)
* namespace [Aspose.Email.Clients.DeliveryService.SendGrid](../../aspose.email.clients.deliveryservice.sendgrid/)
* assembly [Aspose.Email](../../)


