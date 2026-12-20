---
title: "HeaderType"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 290
url: /zh/python-net/aspose.email/headertype/
---

## HeaderType class

表示互联网标准和 RFC 定义的可能出现在 Internet 邮件消息中的标题字段。

HeaderType 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| apparently_to | 当原始邮件中没有 "To:" 收件人时，发送邮件时会插入此字段。这会导致从信封中获取的收件人列在邮件标题中。<br/>            这种行为并不完全正确，MTA 不应修改头部（除插入 Received 行外），在某些情况下可能导致 Bcc 收件人被错误地泄露给非 Bcc 收件人。<br/>            示例：<br/>            Apparently-To: someone@somedomain.com<br/>            <br/>            这是一个不推荐使用的非标准头部，已在 RFC1211 中提及。 |
| approved_by | 发送此消息的邮件列表的版主名称；在发送到受监管的邮件列表的帖子中必需，以便将其分发给列表成员。<br/>            示例：<br/>            Approved-By: someone@somedomain.com<br/>            <br/>            这是一种非标准的电子邮件使用方式。定义于 RFC1036。 |
| bcc | 在不让主要收件人知情的情况下，将电子邮件的副本发送给一个或多个收件人。<br/>            主要收件人列在 To: 和 Cc: 行中。如果您希望将邮件抄送给许多人且每个人都看不到其他收件人，这非常有用。<br/>            如果在收到的邮件中看到此头部，说明出现了问题，因为它不应出现在头部中。 |
| cc | 此头部可视为 "To:" 字段的扩展，用于指定额外的收件人。<br/>            在这种情况下，发送给收件人的电子邮件副本会在邮件中出现收件人的地址。<br/>            如果您希望将邮件抄送给许多人且每个人都能看到其他收件人，这非常有用；与上面的 Bcc 相对。<br/>            此头部会出现在收到的电子邮件中。<br/>            示例：<br/>            Cc: gboyd@netcom.com |
| disposition_notification_to | 当设置 DispositionNotificationTo 字段时，会发出对 MDN（邮件投递通知）的请求。<br/>            收件人的邮件软件（Outlook、Eudora 等）可能会悄悄忽略该请求，或可能提示用户是否允许发送 MDN。<br/>            无法保证 "回执"。<br/>            DispositionNotificationTo 字段实际上已成为请求回执（即 MDN 或邮件投递通知）的标准。 |
| return_receipt_to | 发送者可以通过包含此头部字段来请求回执。<br/>            回执会发送到电子邮件的 Return-Path 地址，而不是 Return-Receipt-To 头部字段中指定的地址。<br/>            此头部是非标准的，且大多数情况下不受支持。<br/>            请改用 Disposition-Notification-To。<br/>            即使被支持，也无法保证一定会发送回执。 |
| comments | 这是在 RFC2822 中定义的自由格式头部字段。<br/>            该头部用于在电子邮件的头部部分放置说明性文字。<br/>            此字段可以包含任意文本。<br/>            示例：<br/>            Comments: Authenticated sender is someone@somedonmain.com. |
| content_type | "Content-Type" 定义了内容的格式（字符集等）。请注意，此头部的取值在 RFC1049 和 MIME（RFC2045）中有不同的定义。查找 MIME-version: 头部以了解 Content-Type 应根据 RFC1049 还是根据 MIME（RFC2045）解释。生成邮件时应使用 MIME 的定义。<br/>            <br/>            在历史上，Content-Type 字段最初在 RFC1049 中提出。当时 Content-Type 并未像 RFC2045 那样区分类型和子类型。<br/>            <br/>            示例：<br/>            Content-Type: text/plain; charset="us-ascii"<br/>            Content-type: text/plain; charset=US-ASCII<br/>            Content-Type: text/plain; charset="iso-8859-1"<br/>            Content-Type: text/plain; charset=koi8-r<br/>            Content-Type: text/plain; charset=unknown-8bit |
| content_transfer_encoding | 这是 MIME 相关标题中的第三个。指示在 MIME 消息体中使用的编码方式。 <br/>            它与电子邮件的投递没有直接关联，但会影响符合 MIME 标准的邮件程序如何解释消息内容。 <br/>            <br/>            定义于 RFC2045。 <br/>            <br/>            Content-Transfer-Encoding: 8bit<br/>            Content-transfer-encoding: 7BIT<br/>            Content-Transfer-Encoding: 7bit<br/>            Content-Transfer-Encoding: base64<br/>            Content-Transfer-Encoding: quoted-printable |
| date | 此标头指定日期（和时间），通常是消息撰写并发送的日期。在 X.400 邮件系统中，是消息提交的时间。一些互联网邮件系统也使用消息提交的日期。如果发送方的计算机省略了此标头，邮件服务器甚至路径上的其他机器可能会添加它。 <br/>            您可能不知道的是, "Date:" 行中的信息来自发送方计算机的时间，可能未正确设置。此外，"Date:" 标头通常表示的是消息撰写时间，而非发送时间。 <br/>            日期格式为：三字符星期几（Sun - Sat），日期数字（1-31）dd，三字符月份名称，四位年份 yyyy，随后是时间（24 小时制）hh:mm:ss 和时区 zzz。时区（zzz）可以是三字符时区缩写，或相对于 UTC（协调世界时——旧格林威治标准时间）的本地时差（小时和分钟），"-" 表示西部，"+" 表示东部。 <br/>            似乎没有标准的时区定义。许多 UNIX 版本支持大量缩写，我找到的最完整列表是 GNU tar 手册中的 Timezone 项以及 Perl 日期处理模块 TIMEZONES 的文档。 <br/>            <br/>            示例：<br/>            Date: Tue, 9 Jan 2001 23:40:00 -0800<br/>            Date: Sun, 1 Apr 2001 22:52:04 EDT<br/>            Date: Mon, 2 Apr 2001 16:02:19 +0200<br/>            Date: Fri, 30 Mar 2001 10:47:15 -0800 |
| from_address | 此字段包含希望发送此消息的人员身份。 <br/>            消息创建过程应默认此字段为单一的已认证机器地址，指示撰写消息的代理（人员、系统或进程）。 <br/>            如果未进行此操作，必须存在 "Sender:" 字段。如果 "From:" 字段以这种方式默认，则 "Sender:" 字段是可选的，并且与 "From:" 字段冗余。 <br/>            <br/>            示例：<br/>            From: "Mr. Some One" someone@somedomain.com |
| followup_to | 在 Usenet 新闻中使用，用于指示对某篇文章的后续讨论（=follow-up）应发送到与被回复文章不同的一组新闻组。 <br/>            最常见的用法是文章发布到多个新闻组，但后续讨论仅在其中一个新闻组进行。 <br/>            <br/>            定义于 RFC 1036: 2.2.3，未在电子邮件中标准化使用。 |
| in_reply_to | 指向此消息所回复的消息的引用。 |
| message_id | 此消息的唯一标识符。 <br/>            定义于 RFC 822: 4.6.1, RFC 1036: 2.1.5。 |
| mime_version | 指示此消息符合 MIME 标准格式，并说明所使用的 MIME 版本。 <br/>            <br/>            定义于 RFC 2045 |
| newsgroups | 在 Usenet 新闻中：此文章发布到的组（或多个组）。 <br/>            某些系统也在电子邮件中提供此标头字段，尽管未在此标准化。 <br/>            不幸的是，此标头字段在电子邮件中可能出现三种不同且相互矛盾的含义： <br/>            (a) 表示同时发送给电子邮件和 Usenet 新闻收件人的文章/消息的新闻组接收者。 <br/>            (b) 在发送到某些邮件到新闻网关的消息中，指示消息要发布到的新闻组。 <br/>            (c) 在对新闻组中某篇文章的个人回复中，指示此讨论最初所在的新闻组。 <br/>            <br/>            定义于 RFC 1036: 2.1.3，未标准化且在电子邮件中使用存在争议。 |
| received | 消息经过的 MTA 路径追踪。 <br/>            <br/>            定义于 RFC 822 |
| return_path | 用于在消息离开使用 "MAIL FROM" 的 SMTP 环境进行最终投递时，传递 MAIL FROM 信封属性中的信息。 /// |
| sender | 提交消息到网络的人员或代理，如果与 From: 标头字段显示的不同。根据 RFC 822 应进行身份验证，但具体何种身份验证方式尚不明确。 |
| reply_to | 此标头字段用于指示发送者希望回复发送到何处。 <br/>            不幸的是，这一点含糊不清，因为存在不同类型的回复，发送者可能希望它们发送到不同的地址。 <br/>            特别是，个人回复仅针对单个人，而群组回复则面向阅读被回复消息的所有人（通常是邮件列表，由于语法不同，不能在此出现新闻组名称，参见 "FollowupTo"）。 |
| subject | 标题、主题、主题行。常用作回复或评论其他消息的线程指示。 |
| to | 主要收件人。 <br/>            <br/>            示例：<br/>            To: someone@somedomain.com |
| references | 指向其他相关消息的引用。 |
| x_mailer | 关于发件人客户端软件的信息。 <br/>            <br/>            示例：<br/>            X-Mailer: Aspose.Email |
| x_confirm_reading_to | 此标头在收到或读取消息时请求自动确认通知。它通常会被忽略；可能有某些软件会对其进行处理。 |
| importance | 获取重要性。 |
| sensitivity | 获取敏感度。 |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

