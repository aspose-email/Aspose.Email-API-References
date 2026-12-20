---
title: "ExchangeClient.SaveMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。将由 URI 指定的邮件消息保存到本地文件系统。邮件消息文件符合 RFC 822 标准，格式为 EML。如果要解析邮件消息文件，请使用 MailMessage"
type: docs
weight: 360
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/savemessage/
---
## SaveMessage(string, string) {#savemessage_1}

将由 URI 指定的邮件消息保存到本地文件系统。邮件消息文件符合 RFC 822 标准（EML）。如果要解析邮件消息文件，请使用 [`MailMessage`](../../../aspose.email/mailmessage/)。

```csharp
public void SaveMessage(string messageUri, string path)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 邮件消息的 Uri |
| path | 字符串 | 保存消息的目标路径 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## SaveMessage(string, Stream) {#savemessage}

保存该消息。

```csharp
public void SaveMessage(string messageUri, Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息的 URI。 |
| stream | Stream | 该流。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


