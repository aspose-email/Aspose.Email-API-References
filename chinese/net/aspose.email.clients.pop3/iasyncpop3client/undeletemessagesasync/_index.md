---
title: "IAsyncPop3Client.UndeleteMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。取消删除邮件。如果有邮件被 POP3 服务器标记为已删除，则会取消标记。"
type: docs
weight: 170
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/undeletemessagesasync/
---
## IAsyncPop3Client.UndeleteMessagesAsync method

恢复已删除的消息。如果有任何消息被 POP3 服务器标记为已删除，则会取消标记。

```csharp
public Task UndeleteMessagesAsync(IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


