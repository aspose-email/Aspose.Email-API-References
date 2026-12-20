---
title: "IGraphClient.Send"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGraphClient 方法。在草稿文件夹中发送消息。草稿消息可以是新消息草稿、回复草稿、全部回复草稿或转发草稿。该消息随后保存在 Sent Items 文件夹中。"
type: docs
weight: 540
url: /zh/net/aspose.email.clients.graph/igraphclient/send/
---
## Send(string) {#send_3}

在草稿文件夹中发送消息。草稿消息可以是新建草稿、回复草稿、全部回复草稿或转发草稿。该消息随后会保存在已发送邮件文件夹中。

```csharp
public void Send(string itemId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | 字符串 | 草稿消息的 Item ID |

### 另请参见

* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MapiMessage) {#send_1}

发送电子邮件消息

```csharp
public void Send(MapiMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要发送的 Mapi 消息 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MapiMessage, bool) {#send_2}

发送电子邮件消息

```csharp
public void Send(MapiMessage message, bool saveToSentItems)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要发送的 Mapi 消息 |
| saveToSentItems | 布尔 | 指示是否将消息保存在 Sent Items 中。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessage) {#send}

发送电子邮件消息

```csharp
public void Send(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | MailMessage[`MailMessage`](../../../aspose.email/mailmessage/) 用于发送 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGraphClient](../)
* namespace [Aspose.Email.Clients.Graph](../../igraphclient/)
* assembly [Aspose.Email](../../../)


