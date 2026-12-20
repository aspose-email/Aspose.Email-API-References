---
title: "IAsyncPop3Client.GetMessageInfoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。获取该邮件的信息"
type: docs
weight: 100
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/getmessageinfoasync/
---
## GetMessageInfoAsync(string, Pop3ListFields, IConnection, CancellationToken) {#getmessageinfoasync_1}

获取该消息的信息

```csharp
public Task<Pop3MessageInfo> GetMessageInfoAsync(string uniqueId, 
    Pop3ListFields fields = Pop3ListFields.Main, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| uniqueId | Pop3ListFields | 消息的唯一标识符 |
| 字段 | IConnection | 我们想获取的字段 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件信息。

### 另请参见

* class [Pop3MessageInfo](../../pop3messageinfo/)
* enum [Pop3ListFields](../../pop3listfields/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## GetMessageInfoAsync(int, Pop3ListFields, IConnection, CancellationToken) {#getmessageinfoasync}

获取该消息的信息

```csharp
public Task<Pop3MessageInfo> GetMessageInfoAsync(int sequenceNumber, 
    Pop3ListFields fields = Pop3ListFields.Main, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | Pop3ListFields | 消息的序列号 |
| 字段 | IConnection | 我们想获取的字段 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件信息。

### 另请参见

* class [Pop3MessageInfo](../../pop3messageinfo/)
* enum [Pop3ListFields](../../pop3listfields/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


