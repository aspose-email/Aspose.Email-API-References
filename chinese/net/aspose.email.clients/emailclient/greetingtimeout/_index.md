---
title: "EmailClient.GreetingTimeout"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailClient 属性。获取或设置在建立连接时使用的问候超时时间。请注意，问候超时不能为无限。电子邮件客户端可能会执行相当长的操作。为了限制操作时间，用户必须使用 Timeout 属性。此属性的值必须具有较长的间隔，以免阻止长期操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能需要很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到连接成功。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式 START TLS SSL/TLS 连接初始化。如果连接模式不匹配，例如服务器等待隐式 SSL 连接而客户端尝试建立非安全或显式 SSL 连接，服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时触发并收到问候字符串，客户端才会尝试下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，从而缩短自动连接建立的时间"
type: docs
weight: 100
url: /zh/net/aspose.email.clients/emailclient/greetingtimeout/
---
## EmailClient.GreetingTimeout property

获取或设置在建立连接时使用的问候超时时间。请注意，问候超时不能为无限。电子邮件客户端可能会执行相当长的操作。为了限制操作时间，用户必须使用 [`Timeout`](../timeout/) 属性。此属性的值必须具有较长的间隔，以免阻止长期操作。但在某些情况下，如果 EmailClient 仅使用 Timeout 属性，建立连接可能需要很长时间。例如，邮件客户端可能使用自动模式来建立连接。在此模式下，电子邮件客户端会遍历所有可能的连接参数，直到连接成功。SMTP、IMAP 和 POP3 服务器在正确建立连接时会向客户端发送问候字符串。服务器可能使用隐式或显式（START TLS）SSL/TLS 连接初始化。如果连接模式不匹配（例如，服务器等待隐式 SSL 连接而客户端尝试建立非安全或显式 SSL 连接），服务器将不会发送问候字符串。在这种情况下，用户将等待很长时间，直到超时触发并收到问候字符串，客户端才会尝试下一个连接选项。为避免此问题，引入了 GreetingTimeout 属性。此属性允许您设置问候字符串的超时时间，并缩短自动连接建立的时间。

```csharp
public int GreetingTimeout { get; set; }
```

### Property Value

以毫秒为单位的问候超时时间

### 另请参见

* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


