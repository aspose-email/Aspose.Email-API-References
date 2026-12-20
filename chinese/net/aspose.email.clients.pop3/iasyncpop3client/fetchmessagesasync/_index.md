---
title: "IAsyncPop3Client.FetchMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。异步获取邮件"
type: docs
weight: 50
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/fetchmessagesasync/
---
## FetchMessagesAsync(IEnumerable&lt;int&gt;, IConnection, CancellationToken) {#fetchmessagesasync}

异步获取消息

```csharp
public Task<IEnumerable<MailMessage>> FetchMessagesAsync(IEnumerable<int> sequenceNumbers, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IEnumerable`1 | 与服务器的连接 |
| sequenceNumbers | IConnection | 邮件的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessagesAsync(IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#fetchmessagesasync_1}

异步获取消息

```csharp
public Task<IEnumerable<MailMessage>> FetchMessagesAsync(IEnumerable<string> uIds, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IEnumerable`1 | 与服务器的连接 |
| uIds | IConnection | 邮件的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


