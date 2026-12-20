---
title: "IAsyncEwsClient.FetchConversationMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。获取指定的会话消息"
type: docs
weight: 240
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/fetchconversationmessagesasync/
---
## IAsyncEwsClient.FetchConversationMessagesAsync method

获取指定的会话消息

```csharp
public Task<MailMessageCollection> FetchConversationMessagesAsync(string conversationId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | 字符串 | 会话的 Id |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* 为 `null` 或 `empty` |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


