---
title: "类 JmapIdentityInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Jmap.JmapIdentityInfo 类。发送身份的名称/电子邮件/replyTo，用作提交邮件时的 From，类似于在 Aspose 的 SmtpClient 上配置 MailAddress 显示名称。"
type: docs
weight: 15650
url: /zh/net/aspose.email.clients.jmap/jmapidentityinfo/
---
## JmapIdentityInfo class

发送身份（在提交邮件时用作 From 的姓名/电子邮件/replyTo）；类似于在 Aspose 的 SmtpClient 上配置 MailAddress + 显示名称。

```csharp
public class JmapIdentityInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [JmapIdentityInfo](jmapidentityinfo/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Bcc](../../aspose.email.clients.jmap/jmapidentityinfo/bcc/) { get; } | 可选的密件抄送 (BCC) 地址列表。 |
| [Email](../../aspose.email.clients.jmap/jmapidentityinfo/email/) { get; } | 身份的电子邮件地址。必填。 |
| [HtmlSignature](../../aspose.email.clients.jmap/jmapidentityinfo/htmlsignature/) { get; } | 附加到外发邮件的 HTML 签名。默认是空字符串。 |
| [Id](../../aspose.email.clients.jmap/jmapidentityinfo/id/) { get; } | 服务器分配的标识符。构建创建负载时省略。 |
| [MayDelete](../../aspose.email.clients.jmap/jmapidentityinfo/maydelete/) { get; } | 指示是否可以删除该身份。服务器分配；构建创建负载时省略。 |
| [Name](../../aspose.email.clients.jmap/jmapidentityinfo/name/) { get; } | 身份的显示名称。默认是空字符串。 |
| [ReplyTo](../../aspose.email.clients.jmap/jmapidentityinfo/replyto/) { get; } | 可选的回复地址列表。 |
| [TextSignature](../../aspose.email.clients.jmap/jmapidentityinfo/textsignature/) { get; } | 附加到外发邮件的文本签名。默认是空字符串。 |

### 另请参见

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


