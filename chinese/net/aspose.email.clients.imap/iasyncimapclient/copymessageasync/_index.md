---
title: "IAsyncImapClient.CopyMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncImapClient 方法。复制消息"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.imap/iasyncimapclient/copymessageasync/
---
## CopyMessageAsync(int, string, IConnection, CancellationToken) {#copymessageasync}

复制消息

```csharp
public Task<string> CopyMessageAsync(int sequenceNumber, string folderName, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | 字符串 | 消息的序列号 |
| folderName | IConnection | 要复制消息的文件夹名称 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

如果服务器支持 UIDPLUS 扩展，则返回已复制消息的唯一 ID；否则返回 null。请阅读更多 https://tools.ietf.org/html/rfc4315

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)

---

## CopyMessageAsync(string, string, IConnection, CancellationToken) {#copymessageasync_1}

复制该消息。

```csharp
public Task<string> CopyMessageAsync(string uniqueId, string folderName, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 连接到服务器。 |
| uniqueId | 字符串 | 消息的 uid。 |
| folderName | IConnection | 要复制消息的文件夹名称。 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

如果服务器支持 UIDPLUS 扩展，则返回复制消息的唯一 ID，否则返回 null。请阅读更多 https://tools.ietf.org/html/rfc4315

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../iasyncimapclient/)
* assembly [Aspose.Email](../../../)


