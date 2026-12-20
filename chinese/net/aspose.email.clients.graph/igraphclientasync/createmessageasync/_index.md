---
title: "IGraphClientAsync.CreateMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步在指定文件夹中创建消息"
type: docs
weight: 90
url: /zh/net/aspose.email.clients.graph/igraphclientasync/createmessageasync/
---
## CreateMessageAsync(string, MapiMessage, CancellationToken) {#createmessageasync_1}

异步在指定文件夹中创建消息。

```csharp
public Task<MapiMessage> CreateMessageAsync(string folderId, MapiMessage message, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | 字符串 | 将在其中创建消息的文件夹的 ID。 |
| message | MapiMessage | 要创建的 [`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateMessageAsync(string, MailMessage, CancellationToken) {#createmessageasync}

异步在指定文件夹中创建邮件。

```csharp
public Task<MailMessage> CreateMessageAsync(string folderId, MailMessage message, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | 字符串 | 将在其中创建邮件消息的文件夹的 ID。 |
| message | MailMessage | 要创建的 [`MailMessage`](../../../aspose.email/mailmessage/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的 [`MailMessage`](../../../aspose.email/mailmessage/)。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


