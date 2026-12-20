---
title: "IAsyncImapClient.ListMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。获取关于一条消息的信息"
type: docs
weight: 230
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/listmessageasync/
---
## ListMessageAsync(int, IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#listmessageasync}

获取关于消息的信息。

```csharp
public Task<ImapMessageInfo> ListMessageAsync(int sequenceNumber, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | IEnumerable`1 | 消息的序列号 |
| messageExtraFields | IConnection | 将请求的消息的额外参数列表。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapMessageInfo](../../imapmessageinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## ListMessageAsync(string, IEnumerable&lt;string&gt;, IConnection, CancellationToken) {#listmessageasync_1}

获取关于消息的信息。

```csharp
public Task<ImapMessageInfo> ListMessageAsync(string uniqueId, 
    IEnumerable<string> messageExtraFields = null, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| uniqueId | IEnumerable`1 | 消息的唯一 Id |
| messageExtraFields | IConnection | 将请求的消息的额外参数列表。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapMessageInfo](../../imapmessageinfo/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


