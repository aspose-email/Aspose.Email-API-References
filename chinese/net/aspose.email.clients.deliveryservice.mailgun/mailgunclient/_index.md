---
title: "类 MailgunClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.DeliveryService.Mailgun.MailgunClient 类。表示 Mailgun 客户端"
type: docs
weight: 1560
url: /zh/net/aspose.email.clients.deliveryservice.mailgun/mailgunclient/
---
## MailgunClient class

表示 Mailgun 客户端

```csharp
public class MailgunClient : IDeliveryServiceClient
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailgunClient](mailgunclient/)(string, string, MailgunRegion) | 初始化 `MailgunClient` 类的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/endpoint/) { get; set; } | 获取或设置 MailgunClient 端点。如果未指定，默认值为 "https://api.mailgun.net"。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [Send](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/send/)(MailMessage, List&lt;string&gt;, CancellationToken?) | 同步发送电子邮件 |
| [SendAsync](../../aspose.email.clients.deliveryservice.mailgun/mailgunclient/sendasync/)(MailMessage, List&lt;string&gt;, CancellationToken?) | 异步发送电子邮件 |

### 另请参见

* interface [IDeliveryServiceClient](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/)
* namespace [Aspose.Email.Clients.DeliveryService.Mailgun](../../aspose.email.clients.deliveryservice.mailgun/)
* assembly [Aspose.Email](../../)


