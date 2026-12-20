---
title: "IEWSClient.Send"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient方法。发送指定的消息"
type: docs
weight: 1400
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/send/
---
## Send(MailMessage) {#send}

发送指定的消息。

```csharp
public void Send(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 消息。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## Send(string, string, string, string) {#send_2}

发送指定的消息

```csharp
public void Send(string from, string to, string subject, string body)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | 字符串 | 发件人地址 |
| to | 字符串 | 收件人地址 |
| 主题 | 字符串 | 消息的主题 |
| 正文 | 字符串 | 消息的正文 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## Send(MailMessage, FollowUpOptions) {#send_1}

发送消息。

```csharp
public void Send(MailMessage message, FollowUpOptions messageOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要发送的[`MailMessage`](../../../aspose.email/mailmessage/)。 |
| messageOptions | FollowUpOptions | 表示使用跟进标记和投票按钮的附加选项的[`FollowUpOptions`](../../../aspose.email.mapi/followupoptions/)。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [FollowUpOptions](../../../aspose.email.mapi/followupoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


