---
title: "IGraphClientAsync.SendAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClientAsync 方法。异步通过其 ID 发送草稿邮件"
type: docs
weight: 470
url: /zh/net/aspose.email.clients.graph/igraphclientasync/sendasync/
---
## SendAsync(string, CancellationToken) {#sendasync_3}

异步按 ID 发送草稿邮件。

```csharp
public Task SendAsync(string itemId, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | 字符串 | 要发送的草稿邮件的 ID。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步发送操作的任务。

### 另请参见

* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MapiMessage, CancellationToken) {#sendasync_2}

异步发送一个 [`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。

```csharp
public Task SendAsync(MapiMessage message, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要发送的[`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步发送操作的任务。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MapiMessage, bool, CancellationToken) {#sendasync_1}

异步发送一个[`MapiMessage`](../../../aspose.email.mapi/mapimessage/)并可选择保存到已发送项。

```csharp
public Task SendAsync(MapiMessage message, bool saveToSentItems, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要发送的[`MapiMessage`](../../../aspose.email.mapi/mapimessage/)。 |
| saveToSentItems | 布尔 | 是否将消息保存到已发送项。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步发送操作的任务。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)

---

## SendAsync(MailMessage, CancellationToken) {#sendasync}

异步发送一个[`MailMessage`](../../../aspose.email/mailmessage/)。

```csharp
public Task SendAsync(MailMessage message, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要发送的[`MailMessage`](../../../aspose.email/mailmessage/)。 |
| 取消令牌 | CancellationToken | 在等待任务完成期间要观察的取消令牌。 |

### 返回值

表示异步发送操作的任务。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGraphClientAsync](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclientasync/)
* assembly [Aspose.Email](../../../)


