---
title: "接口 IAsyncSmtpClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Smtp.IAsyncSmtpClient 接口。允许应用程序使用简单邮件传输协议 SMTP 发送消息"
type: docs
weight: 15890
url: /zh/net/aspose.email.clients.smtp/iasyncsmtpclient/
---
## IAsyncSmtpClient interface

允许应用程序使用简单邮件传输协议（SMTP）发送消息。

```csharp
public interface IAsyncSmtpClient : IDisposable
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [ForwardAsync](../../aspose.email.clients.smtp/iasyncsmtpclient/forwardasync/)(SmtpForward) | 将指定的消息转发给收件人。 |
| [NoopAsync](../../aspose.email.clients.smtp/iasyncsmtpclient/noopasync/)(IConnection, CancellationToken) | 'No operation' 命令 |
| [SendAsync](../../aspose.email.clients.smtp/iasyncsmtpclient/sendasync/)(SmtpSend) | 发送指定的消息。 |
| [ValidateCredentialsAsync](../../aspose.email.clients.smtp/iasyncsmtpclient/validatecredentialsasync/)(IConnection, CancellationToken) | 执行凭据验证 |

### 另请参见

* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


