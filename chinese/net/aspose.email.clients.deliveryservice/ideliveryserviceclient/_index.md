---
title: "IDeliveryServiceClient 接口"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.DeliveryService.IDeliveryServiceClient 接口。表示 DeliveryServiceClient 的契约。"
type: docs
weight: 1550
url: /zh/net/aspose.email.clients.deliveryservice/ideliveryserviceclient/
---
## IDeliveryServiceClient interface

表示 DeliveryServiceClient 的契约

```csharp
public interface IDeliveryServiceClient : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/endpoint/) { get; set; } | 获取或设置 DeliveryService 端点。如果未指定，默认值为 MailGunClient 的 https://api.mailgun.net 和 SendGridClient 的 https://api.sendgrid.com。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Send](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/send/)(MailMessage, List&lt;string&gt;, CancellationToken?) | 同步发送电子邮件 |
| [SendAsync](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/sendasync/)(MailMessage, List&lt;string&gt;, CancellationToken?) | 异步发送电子邮件 |

### 另请参见

* namespace [Aspose.Email.Clients.DeliveryService](../../aspose.email.clients.deliveryservice/)
* assembly [Aspose.Email](../../)


