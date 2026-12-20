---
title: "ExchangeClient.AppendMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。将邮件消息上传到指定的文件夹"
type: docs
weight: 90
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/appendmessage/
---
## AppendMessage(string, MailMessage) {#appendmessage}

将邮件消息上传到指定的文件夹

```csharp
public string AppendMessage(string folder, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于上传消息的文件夹 |
| message | MailMessage | 要上传的消息 |

### 返回值

已创建消息的 uri

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 未指定文件夹 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *message* 为 `null` |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MailMessage, bool) {#appendmessage_1}

将邮件消息上传到指定的文件夹

```csharp
public string AppendMessage(string folder, MailMessage message, bool markAsSent)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | 字符串 | 用于上传消息的文件夹的 URI |
| message | MailMessage | 要上传的消息 |
| markAsSent | 布尔 | 一个指示该消息应作为已发送邮件还是草稿追加的值。 |

### 返回值

已创建消息的 uri

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 未指定文件夹 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *message* 为 `null` |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


