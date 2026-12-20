---
title: "SmtpClient.SucceededSending"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SmtpClient 事件。添加或移除订阅者以接收邮件发送成功的通知。请注意，通知将在其他线程中触发，因此您应实现线程安全的事件处理程序。还需注意，如果客户端在多连接模式下运行，此事件对邮件客户端实例是通用的，所有连接的消息都将通过此事件处理。因此，客户必须在代码中分析来自事件的消息，以了解哪个消息对应哪个操作。"
type: docs
weight: 120
url: /zh/net/aspose.email.clients.smtp/smtpclient/succeededsending/
---
## SmtpClient.SucceededSending event

添加或移除对邮件发送成功的通知订阅者。请注意，通知将在其他线程中触发，因此您需要实现线程安全的事件处理程序。还需注意，此事件对邮件客户端实例是通用的，如果客户端以多连接模式运行，所有连接的消息都将通过此事件处理。因此，用户必须在代码中分析事件传递的消息，以了解哪个消息对应哪个操作。

```csharp
public event EventHandler<MailMessageEventArgs> SucceededSending;
```

### 另请参见

* class [MailMessageEventArgs](../../mailmessageeventargs/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


