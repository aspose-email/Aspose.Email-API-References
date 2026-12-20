---
title: "IGmailClientAsync.AppendMessageAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步将消息追加到默认 INBOX 标签"
type: docs
weight: 10
url: /zh/net/aspose.email.clients.google/igmailclientasync/appendmessageasync/
---
## AppendMessageAsync(MailMessage, CancellationToken) {#appendmessageasync_1}

异步将消息追加到默认的 "INBOX" 标签。

```csharp
public Task<string> AppendMessageAsync(MailMessage msg, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要追加的消息。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含消息 ID。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## AppendMessageAsync(MailMessage, string, CancellationToken) {#appendmessageasync}

异步将消息追加到指定的标签。

```csharp
public Task<string> AppendMessageAsync(MailMessage msg, string labelName, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要追加的消息。 |
| labelName | 字符串 | 标签名称。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含消息 ID。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


