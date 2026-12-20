---
title: "IAsyncImapClient.UndeleteMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。将具有指定序列号的消息标记为未删除"
type: docs
weight: 400
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/undeletemessageasync/
---
## UndeleteMessageAsync(int, long, IConnection, CancellationToken) {#undeletemessageasync}

将具有指定序列号的邮件标记为未删除

```csharp
public Task UndeleteMessageAsync(int sequenceNumber, long modificationSequence = 0, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | Int64 | 消息的序列号 |
| modificationSequence | IConnection | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## UndeleteMessageAsync(string, long, IConnection, CancellationToken) {#undeletemessageasync_1}

将具有指定序列号的邮件标记为未删除。

```csharp
public Task UndeleteMessageAsync(string uniqueId, long modificationSequence = 0, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| uniqueId | Int64 | 消息的唯一 Id |
| modificationSequence | IConnection | 修改序列。请阅读更多 https://tools.ietf.org/html/rfc7162 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


