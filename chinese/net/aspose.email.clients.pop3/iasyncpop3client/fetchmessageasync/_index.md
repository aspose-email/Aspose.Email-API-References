---
title: "IAsyncPop3Client.FetchMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncPop3Client 方法。获取邮件"
type: docs
weight: 40
url: /zh/net/aspose.email.clients.pop3/iasyncpop3client/fetchmessageasync/
---
## FetchMessageAsync(string, IConnection, CancellationToken) {#fetchmessageasync_1}

获取消息

```csharp
public Task<MailMessage> FetchMessageAsync(string uniqueId, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | 字符串 | 与服务器的连接 |
| uniqueId | IConnection | 消息的唯一标识符 |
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

## FetchMessageAsync(int, IConnection, CancellationToken) {#fetchmessageasync}

获取消息

```csharp
public Task<MailMessage> FetchMessageAsync(int sequenceNumber, IConnection connection = null, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | Int32 | 与服务器的连接 |
| sequenceNumber | IConnection | 消息的序列号 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

邮件

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


