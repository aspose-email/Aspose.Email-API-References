---
title: "Aspose::Email::HeaderType 类"
linktitle: "HeaderType"
articleTitle: "HeaderType"
second_title: "Aspose.Email for C++"
description: "表示互联网标准和 RFC 定义的可能出现在互联网邮件消息中的头字段。"
type: docs
weight: 10
url: /zh/cpp/aspose.email/headertype/
---

## HeaderType class

表示互联网标准和 RFC 定义的可能出现在互联网邮件消息中的头字段。

## 方法

| 名称 | 描述 |
| --- | --- |
| [Equals](./equals/) | 返回一个布尔值，指示传入的对象 obj 是否等于此对象。 |
| [get_ApparentlyTo](./get_apparentlyto/) | 在原始邮件中没有 "To:" 收件人时，通过发送电子邮件插入。此操作会将从信封派生的收件人列在邮件标题中。此行为并不完全正确，MTA 不应修改头部（除插入 Received 行外），在某些情况下可能导致 Bcc 收件人被错误地泄露给非 Bcc 收件人。示例：Apparently-To: someo .nosp@m. ne@s .nosp@m. omedo .nosp@m. main .nosp@m. .com |
| [get_ApprovedBy](./get_approvedby/) | 发送此消息的邮件列表的版主名称；在发送到受监管的邮件列表的帖子中是必需的，以便将其分发给列表成员。示例：Approved-By: someo .nosp@m. ne@s .nosp@m. omedo .nosp@m. main .nosp@m. .com |
| [get_Bcc](./get_bcc/) | 向一个或多个收件人发送的电子邮件副本，主收件人并不知情。主收件人在 To: 和 Cc: 行中列出。如果您想将消息抄送给许多人而不让他们看到其他收件人，这非常有用。如果在收到的邮件中看到此头部，说明有问题，因为它不应出现在头部中。 |
| [get_CC](./get_cc/) | 此头部可视为 "To:" 字段的扩展，用于指定额外的收件人。在这种情况下，发送给收件人的电子邮件副本会在消息中出现收件人的地址。如果您想将消息抄送给许多人且每个人都能看到其他收件人，这很有用；与上面的 Bcc 相对。此头部会出现在收到的电子邮件中。示例：Cc: gboyd .nosp@m. @net .nosp@m. com.c .nosp@m. om |
| [get_Comments](./get_comments/) | 这是在 RFC2822 中定义的自由格式头字段。该头部用于在电子邮件的头部放置说明性文本。该字段可以包含任意文本。示例：Comments: Authenticated sender is someo .nosp@m. ne@s .nosp@m. omedo .nosp@m. nmai .nosp@m. n.com . |
| [get_ContentTransferEncoding](./get_contenttransferencoding/) | MIME 相关头部中的第三个。指示 MIME 消息正文使用的编码方式。它与电子邮件的投递没有直接关系，但会影响 MIME 兼容的邮件程序如何解释消息内容。 |
| [get_ContentType](./get_contenttype/) | "Content-Type" 定义内容的格式（字符集等）。请注意，此头部的取值在 RFC1049 和 MIME（RFC2045）中有不同的定义。查找 MIME-version: 头部以了解 Content-Type 应根据 RFC1049 还是根据 MIME（RFC2045）进行解释。生成邮件时应使用 MIME 的定义。 |
| [get_Date](./get_date/) | 此头部指定日期（和时间），通常是消息撰写并发送的日期。在 X.400 邮件系统中，是消息提交的时间。一些互联网邮件系统也使用消息提交的日期。如果发送方的计算机省略了此头部，邮件服务器甚至路径上的其他机器可能会添加它。您可能不知道的是，"Date:" 行的信息来自发送方计算机的时间，可能设置不正确。此外，"Date:" 头部通常不表示消息发送的时间，而仅表示撰写的时间。日期格式为：3 个字符的星期几（Sun - Sat），日期号（1-31）dd，3 个字符的月份名称，4 位年份 yyyy，随后是时间（24 小时制）hh:mm:ss 和时区 zzz。时区（zzz）可以是 3 个字符的时区缩写，或相对于 UTC（协调世界时——旧格林威治标准时间）的本地时差（小时和分钟）。"-" 表示西侧，"+" 表示东侧。似乎没有标准的时区定义。许多 UNIX 版本支持大量缩写，我找到的最完整列表是 GNU tar 手册中的 Timezone 项以及 Perl 日期处理模块 TIMEZONES 的文档。 |
| [get_DispositionNotificationTo](./get_dispositionnotificationto/) | 当设置 DispositionNotificationTo 字段时，会发出对 MDN（消息送达通知）的请求。收件人的邮件软件（Outlook、Eudora 等）可能会静默忽略该请求，或弹出提示让用户授权发送 MDN。无法保证 "回执"。DispositionNotificationTo 字段已成为请求回执（即 MDN 或消息送达通知）的事实标准。 |
| [get_FollowupTo](./get_followupto/) | 在 Usenet 新闻中使用，用于指示对某篇文章的后续讨论（=跟进）应转到与被回复文章不同的一组新闻组。最常见的用法是当一篇文章发布到多个新闻组时，后续讨论仅在其中的一个新闻组进行。 |
| [get_From](./get_from/) | 此字段包含希望发送此消息的人员身份。消息创建过程应默认将此字段设为单个已认证的机器地址，表示撰写消息的代理（人、系统或进程）。如果未这样做，必须存在 "Sender:" 字段。如果 "From:" 字段已按此方式默认，则 "Sender:" 字段为可选，并且与 "From:" 字段冗余。 |
| [get_Importance](./get_importance/) | 获取重要性。 |
| [get_InReplyTo](./get_inreplyto/) | 引用此消息所回复的消息。 |
| [get_MessageID](./get_messageid/) | 此消息的唯一标识。定义于 RFC 822: 4.6.1，RFC 1036: 2.1.5。 |
| [get_MIMEVersion](./get_mimeversion/) | 指示此消息符合 MIME 标准的格式，并指明所使用的 MIME 版本。 |
| [get_Newsgroups](./get_newsgroups/) | 在 Usenet 新闻中：发布此文章的组（或多个组）。某些系统也会在电子邮件中提供此标头字段，尽管它在那里并未标准化。不幸的是，此标头字段在电子邮件中可能出现三种不同且相互矛盾的含义：(a) 表示同时发送给电子邮件和 Usenet 新闻收件人的文章/消息的新闻组收件人。(b) 在发送给某些邮件到新闻网关的消息中，指示要发布到的新闻组。(c) 在对新闻组中文章的个人回复中，指示此讨论最初所在的新闻组。 |
| [get_Received](./get_received/) | 消息已经过的 MTA 路径。 |
| [get_References](./get_references/) | 与其他相关消息的引用。 |
| [get_ReplyTo](./get_replyto/) | 此标头字段旨在指示发件人希望回复发送到何处。不幸的是，这很模糊，因为有不同类型的回复，发件人可能希望发送到不同的地址。特别是，有仅针对单个人的个人回复，以及针对阅读被回复消息的整个人群的群组回复（通常是邮件列表，因语法不同此处不能出现新闻组名称，参见 “FollowupTo”。） |
| [get_ReturnPath](./get_returnpath/) | 用于在最终投递时传递来自 MAIL FROM 信封属性的信息，当消息离开使用 “MAIL FROM” 的 SMTP 环境时。/// |
| [get_ReturnReceiptTo](./get_returnreceiptto/) | 发送者可以通过包含此标头字段请求回执。回执将发送到 Return-Path 地址，而不是 Return-Receipt-To 标头字段中指定的地址。此标头是非标准的，且大多不受支持。请改用 Disposition-Notification-To。即使受支持，也不能保证会发送回执。 |
| [get_Sender](./get_sender/) | 提交消息到网络的人员或代理，如果与 From: 标头字段显示的不同。根据 RFC 822 应进行身份验证，但具体哪种身份验证方式尚不明确。 |
| [get_Sensitivity](./get_sensitivity/) | 获取敏感度。 |
| [get_Subject](./get_subject/) | 标题、标题行、主题。通常用作对其他消息进行回复或评论的线程指示器。 |
| [get_To](./get_to/) | 主要收件人。 |
| [get_XConfirmReadingTo](./get_xconfirmreadingto/) | 此标头请求在消息被接收或阅读时发送自动确认通知。通常会被忽略；可能有某些软件会对此进行处理。 |
| [get_XMailer](./get_xmailer/) | 关于发件人客户端软件的信息。 |
| [GetHashCode](./gethashcode/) | 作为特定类型的哈希函数。 |
| [to_String](./to_string/) | 执行从 HeaderType 到 System::String 的隐式转换。 |
| [ToString](./tostring/) | 返回一个 T:System::String，表示当前的 T:System::Object。 |

