---
title: "IGmailClient.AppendMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClient 方法。直接将消息追加到 INBOX，类似于 IMAP APPEND，绕过大多数扫描和分类。不发送消息"
type: docs
weight: 10
url: /zh/net/aspose.email.clients.google/igmailclient/appendmessage/
---
## AppendMessage(MailMessage) {#appendmessage}

直接将消息追加到 INBOX，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。

```csharp
public string AppendMessage(MailMessage msg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 将被追加的 MailMerssage。 |

### 返回值

已追加消息的 Id。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MailMessage, string) {#appendmessage_1}

直接将消息追加到仅此用户的邮箱，类似于 IMAP APPEND，绕过大多数扫描和分类。不会发送消息。

```csharp
public string AppendMessage(MailMessage msg, string labelName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 将被追加的 MailMerssage。 |
| labelName | 字符串 | 将应用于已追加消息的标签名称。如果名称为 null 或为空，则会应用标签 INBOX。 |

### 返回值

已追加消息的 Id。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)


