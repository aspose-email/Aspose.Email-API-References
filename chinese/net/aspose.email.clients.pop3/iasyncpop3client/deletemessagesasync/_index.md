---
title: "IAsyncPop3Client.DeleteMessagesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。删除所有消息"
type: docs
weight: 30
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/deletemessagesasync/
---
## IAsyncPop3Client.DeleteMessagesAsync method

删除所有消息

```csharp
public Task DeleteMessagesAsync(IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


