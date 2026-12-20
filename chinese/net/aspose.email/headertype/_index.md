---
title: "类 HeaderType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.HeaderType 类。标识互联网邮件的标准头部，如 From、Subject 或 ContentType。"
type: docs
weight: 16380
url: /zh/net/aspose.email/headertype/
---
## HeaderType class

标识互联网消息的标准标题，例如 `From`、`Subject` 或 `Content-Type`。

```csharp
public sealed class HeaderType
```

## 属性

| 名称 | 描述 |
| --- | --- |
| static [ApparentlyTo](../../aspose.email/headertype/apparentlyto/) { get; } | 获取 `Apparently-To` 头部：收件人，由某些服务器在邮件没有 `To` 头部时添加。非标准；可能泄露 BCC 收件人。 |
| static [ApprovedBy](../../aspose.email/headertype/approvedby/) { get; } | 获取 `Approved-By` 头部：批准在受监管邮件列表中发布的消息的版主（RFC 1036）。在电子邮件中非标准。 |
| static [Bcc](../../aspose.email/headertype/bcc/) { get; } | 获取 `Bcc` 头部：盲目抄送收件人，其他收件人看不到。该头部在邮件投递前会被移除。 |
| static [CC](../../aspose.email/headertype/cc/) { get; } | 获取 `Cc` 头部：抄送收件人，所有收件人都能看到。 |
| static [Comments](../../aspose.email/headertype/comments/) { get; } | 获取 `Comments` 头部：关于邮件的自由文本（RFC 2822）。 |
| static [ContentTransferEncoding](../../aspose.email/headertype/contenttransferencoding/) { get; } | 获取 `Content-Transfer-Encoding` 头部：正文在传输时的编码方式，例如 `7bit`、`8bit`、`base64` 或 `quoted-printable`（RFC 2045）。 |
| static [ContentType](../../aspose.email/headertype/contenttype/) { get; } | 获取 `Content-Type` 头部：内容的媒体类型及其参数，例如 `text/plain; charset=\"utf-8\"`（RFC 2045）。 |
| static [Date](../../aspose.email/headertype/date/) { get; } | 获取 `Date` 头部：邮件撰写的日期和时间，格式为 `Tue, 9 Jan 2001 23:40:00 -0800`。该时间来源于发送者计算机的时钟。 |
| static [DispositionNotificationTo](../../aspose.email/headertype/dispositionnotificationto/) { get; } | 获取 `Disposition-Notification-To` 头部：发送已读回执（消息处置通知）的地址。收件人的客户端可能会忽略此请求。 |
| static [FollowupTo](../../aspose.email/headertype/followupto/) { get; } | 获取 `Followup-To` 头部：后续讨论应发送到的新闻组（RFC 1036）。在电子邮件中非标准。 |
| static [From](../../aspose.email/headertype/from/) { get; } | 获取 `From` 标头：消息的作者。 |
| static [Importance](../../aspose.email/headertype/importance/) { get; } | 获取 `Importance` 标头：消息的重要性：低、普通或高。 |
| static [InReplyTo](../../aspose.email/headertype/inreplyto/) { get; } | 获取 `In-Reply-To` 标头：此消息回复的消息的 `Message-ID`。 |
| static [MessageID](../../aspose.email/headertype/messageid/) { get; } | 获取 `Message-ID` 标头：消息的唯一标识符（RFC 822，RFC 1036）。 |
| static [MIMEVersion](../../aspose.email/headertype/mimeversion/) { get; } | 获取 `MIME-Version` 标头：消息所使用的 MIME 版本（RFC 2045）。 |
| static [Newsgroups](../../aspose.email/headertype/newsgroups/) { get; } | 获取 `Newsgroups` 标头：Usenet 文章发布到的新闻组（RFC 1036）。在电子邮件中不是标准字段，且含义不同。 |
| static [Received](../../aspose.email/headertype/received/) { get; } | 获取 `Received` 标头：每个邮件服务器在消息传递过程中添加的记录（RFC 822）。 |
| static [References](../../aspose.email/headertype/references/) { get; } | 获取 `References` 标头：对话中早期消息的 `Message-ID` 值。 |
| static [ReplyTo](../../aspose.email/headertype/replyto/) { get; } | 获取 `Reply-To` 标头：回复应发送到的地址（当其与作者不同）。 |
| static [ReturnPath](../../aspose.email/headertype/returnpath/) { get; } | 获取 `Return-Path` 标头：退回邮件的地址，即信封发件人（`MAIL FROM`），在最终投递时添加。 |
| static [ReturnReceiptTo](../../aspose.email/headertype/returnreceiptto/) { get; } | 获取 `Return-Receipt-To` 标头：请求送达回执。非标准且很少被支持；请改用 `Disposition-Notification-To`。 |
| static [Sender](../../aspose.email/headertype/sender/) { get; } | 获取 `Sender` 标头：提交消息的个人或代理（当其与 `From` 中的作者不同）。 |
| static [Sensitivity](../../aspose.email/headertype/sensitivity/) { get; } | 获取 `Sensitivity` 标头：消息的敏感度：个人、私密或公司机密。 |
| static [Subject](../../aspose.email/headertype/subject/) { get; } | 获取 `Subject` 标头：消息的主题。 |
| static [To](../../aspose.email/headertype/to/) { get; } | 获取 `To` 标头：主要收件人。 |
| static [XConfirmReadingTo](../../aspose.email/headertype/xconfirmreadingto/) { get; } | 获取 `X-Confirm-Reading-To` 标头：请求阅读确认。非标准且通常被忽略。 |
| static [XMailer](../../aspose.email/headertype/xmailer/) { get; } | 获取 `X-Mailer` 标头：创建消息的软件。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email/headertype/equals/)(object) | 确定指定的对象是否为相同的标头类型。 |
| override [GetHashCode](../../aspose.email/headertype/gethashcode/)() | 返回标头类型的哈希码。 |
| override [ToString](../../aspose.email/headertype/tostring/)() | 返回标头的名称，例如 `Return-Path`。 |
| [implicit operator](../../aspose.email/headertype/op_implicit/) | 执行从 `HeaderType` 到字符串的隐式转换。 |

## 备注

[`ToString`](./tostring/) returns the name of the header as it appears in a message, such as `Return-Path`.

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


