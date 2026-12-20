---
title: "IAsyncPop3Client.DeleteMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。删除该消息"
type: docs
weight: 20
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/deletemessageasync/
---
## DeleteMessageAsync(int, IConnection, CancellationToken) {#deletemessageasync}

删除消息

```csharp
public Task DeleteMessageAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | IConnection | 消息的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## DeleteMessageAsync(string, IConnection, CancellationToken) {#deletemessageasync_1}

删除消息

```csharp
public Task DeleteMessageAsync(string uniqueId, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| uniqueId | IConnection | 消息的唯一标识符 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

## 备注

POP3 服务器将消息标记为已删除。POP3 服务器实际上不会删除该消息，直到 POP3 会话进入 UPDATE 状态。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


