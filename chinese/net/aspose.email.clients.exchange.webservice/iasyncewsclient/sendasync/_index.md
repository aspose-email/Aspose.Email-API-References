---
title: "IAsyncEwsClient.SendAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。发送消息"
type: docs
weight: 610
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/sendasync/
---
## IAsyncEwsClient.SendAsync method

发送消息。

```csharp
public Task SendAsync(MailMessage message, FollowUpOptions messageOptions = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 消息。 |
| messageOptions | FollowUpOptions | 表示使用跟进标记和投票按钮的附加选项的[`FollowUpOptions`](../../../aspose.email.mapi/followupoptions/)。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [FollowUpOptions](../../../aspose.email.mapi/followupoptions/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


