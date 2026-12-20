---
title: "IAsyncPop3Client.GetMessageUniqueIdAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。获取邮件唯一标识"
type: docs
weight: 120
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/getmessageuniqueidasync/
---
## IAsyncPop3Client.GetMessageUniqueIdAsync method

获取消息唯一标识

```csharp
public Task<string> GetMessageUniqueIdAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | IConnection | 消息的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件唯一标识。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


