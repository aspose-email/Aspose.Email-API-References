---
title: "类 SendGridClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.DeliveryService.SendGrid.SendGridClient 类。表示 SendGrid 客户端"
type: docs
weight: 1590
url: /zh/net/aspose.email.clients.deliveryservice.sendgrid/sendgridclient/
---
## SendGridClient class

表示 SendGrid 客户端

```csharp
public class SendGridClient : IDeliveryServiceClient
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SendGridClient](sendgridclient/)(string, bool, SendGridRegion) | 初始化 `SendGridClient` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndPoint](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/endpoint/) { get; set; } | 获取或设置 SendGridClient 端点。如果未指定，默认值为 "https://api.sendgrid.com"。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [Dispose](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [Send](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/send/)(MailMessage, List&lt;string&gt;, CancellationToken?) | 同步发送电子邮件 |
| [SendAsync](../../aspose.email.clients.deliveryservice.sendgrid/sendgridclient/sendasync/)(MailMessage, List&lt;string&gt;, CancellationToken?) | 异步发送电子邮件 |

### 另请参见

* interface [IDeliveryServiceClient](../../aspose.email.clients.deliveryservice/ideliveryserviceclient/)
* namespace [Aspose.Email.Clients.DeliveryService.SendGrid](../../aspose.email.clients.deliveryservice.sendgrid/)
* assembly [Aspose.Email](../../)


