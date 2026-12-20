---
title: "IAsyncPop3Client.GetMessageHeadersAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。获取邮件标题"
type: docs
weight: 90
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/getmessageheadersasync/
---
## GetMessageHeadersAsync(int, IConnection, CancellationToken) {#getmessageheadersasync}

获取消息头部

```csharp
public Task<HeaderCollection> GetMessageHeadersAsync(int sequenceNumber, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | IConnection | 消息的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件标题

### 另请参见

* class [HeaderCollection](../../../aspose.email.mime/headercollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## GetMessageHeadersAsync(string, IConnection, CancellationToken) {#getmessageheadersasync_1}

获取消息头部

```csharp
public Task<HeaderCollection> GetMessageHeadersAsync(string uniqueId, 
    IConnection connection = null, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| uniqueId | IConnection | 消息的唯一标识符 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件标题

### 另请参见

* class [HeaderCollection](../../../aspose.email.mime/headercollection/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


