---
title: "IGmailClientAsync.FetchMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步获取指定 ID 的 Gmail 消息"
type: docs
weight: 230
url: /zh/net/aspose.email.clients.google/igmailclientasync/fetchmessageasync/
---
## IGmailClientAsync.FetchMessageAsync method

异步按 ID 获取 Gmail 消息。

```csharp
public Task<MailMessage> FetchMessageAsync(string id, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | 字符串 | 消息 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`MailMessage`](../../../aspose.email/mailmessage/)。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


