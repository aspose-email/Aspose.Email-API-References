---
title: "HeaderType"
second_title: "Aspose.Email for Android via Java API 参考"
description: "表示互联网标准和 RFC 定义的可能出现在互联网邮件消息中的标题字段。"
type: docs
weight: 157
url: /zh/androidjava/com.aspose.email/headertype/
---

**Inheritance:**
java.lang.Object
```
public final class HeaderType
```

表示互联网标准和 RFC 定义的可能出现在互联网邮件消息中的标题字段。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | 返回一个布尔值，指示传入的对象 obj 是否等于此对象。 |
| [getApparentlyTo()](#getApparentlyTo--) | 当原始邮件中没有 'To:' 收件人时，通过发送电子邮件进行插入。 |
| [getApprovedBy()](#getApprovedBy--) | 发送此消息的邮件列表的版主名称；在发送到受监管的邮件列表的帖子中，这是必要的，以允许其分发给列表成员。 |
| [getBcc()](#getBcc--) | 一份发送给一个或多个收件人但主收件人未知的电子邮件副本。 |
| [getCC()](#getCC--) | 此标头可视为 'To:' 字段的扩展，因为它用于指定额外的收件人。 |
| [getClass()](#getClass--) |  |
| [getComments()](#getComments--) | 这是在 RFC2822 中定义的自由格式标头字段。 |
| [getContentTransferEncoding()](#getContentTransferEncoding--) | MIME 相关标头中的第三个。 |
| [getContentType()](#getContentType--) | ‘Content-Type’ 定义了内容的格式（字符集等）。请注意，此标头的取值在 RFC1049 和 MIME（RFC2045）中有不同的定义方式。 |
| [getDate()](#getDate--) | 此标头指定日期（和时间），通常是消息撰写并发送的日期。 |
| [getDispositionNotificationTo()](#getDispositionNotificationTo--) | 当设置 DispositionNotificationTo 字段时，会发出对 MDN（消息投递通知）的请求。 |
| [getFollowupTo()](#getFollowupTo--) | 在 Usenet 新闻中使用，以指示对文章的后续讨论（=follow-up）应发送到与被回复文章不同的一组新闻组。 |
| [getFrom()](#getFrom--) | 此字段包含希望发送此消息的人员身份。 |
| [getImportance()](#getImportance--) | 获取重要性。 |
| [getInReplyTo()](#getInReplyTo--) | 指向此消息所回复的消息。 |
| [getMIMEVersion()](#getMIMEVersion--) | 指示此消息符合 MIME 标准格式，并指明使用的 MIME 版本。 |
| [getMessageID()](#getMessageID--) | 此消息的唯一标识符。 |
| [getNewsgroups()](#getNewsgroups--) | 在 Usenet 新闻中：此文章发布到的组（或多个组）。 |
| [getReceived()](#getReceived--) | 消息经过的 MTA 路径追踪。 |
| [getReferences()](#getReferences--) | 指向其他相关消息的引用。 |
| [getReplyTo()](#getReplyTo--) | 此标头字段用于指示发送者希望回复发送到何处。 |
| [getReturnPath()](#getReturnPath--) | 在消息离开使用 'MAIL FROM' 的 SMTP 环境进行最终投递时，用于传递 MAIL FROM 信封属性中的信息。 |
| [getReturnReceiptTo()](#getReturnReceiptTo--) | 发送者可以通过包含此标头字段来请求回执。 |
| [getSender()](#getSender--) | 如果与 From: 标头字段显示的不同，则为提交消息到网络的人员或代理。 |
| [getSensitivity()](#getSensitivity--) | 获取敏感度。 |
| [getSubject()](#getSubject--) | 标题、标题、主题。 |
| [getTo()](#getTo--) | 主要收件人。 |
| [getXConfirmReadingTo()](#getXConfirmReadingTo--) | 此标头请求在收到或阅读邮件时发送自动确认通知。 |
| [getXMailer()](#getXMailer--) | 关于发件人客户端软件的信息。 |
| [hashCode()](#hashCode--) | 作为特定类型的哈希函数。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 返回表示当前 Object 的 String。 |
| [toString(HeaderType type)](#toString-com.aspose.email.HeaderType-) | 执行从 [HeaderType](../../com.aspose.email/headertype) 到 String 的隐式转换。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


返回一个布尔值，指示传入的对象 obj 是否等于此对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于比较的 HeaderType 对象。 |

**Returns:**
boolean - 如果对象相等则返回 true，否则返回 false
### getApparentlyTo() {#getApparentlyTo--}
```
public static HeaderType getApparentlyTo()
```


当原始邮件中没有 'To:' 收件人时，发送邮件时会插入此标头。这会导致从信封中派生的收件人列在邮件标题中。此行为并不完全正确，MTAs 不应修改标头（除插入 Received 行外），在某些情况下可能导致 Bcc 收件人错误地泄露给非 Bcc 收件人。示例：Apparently-To: someone@somedomain.com 此非标准标头不鼓励使用，已在 RFC1211 中提及。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getApprovedBy() {#getApprovedBy--}
```
public static HeaderType getApprovedBy()
```


发送此消息的邮件列表的版主名称；在发送到受监管的邮件列表的帖子中必需，以便将其分发给列表成员。示例：Approved-By: someone@somedomain.com 此非标准的电子邮件用法。定义于 RFC1036。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getBcc() {#getBcc--}
```
public static HeaderType getBcc()
```


在不让主要收件人知情的情况下发送给一个或多个收件人的电子邮件副本。主要收件人列在 To: 和 Cc: 行中。如果您希望将邮件抄送给许多人而不让他们相互看到其他收件人，这很有用。如果在收到的邮件中看到此标头，则说明有问题，因为它不会出现在标头中。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getCC() {#getCC--}
```
public static HeaderType getCC()
```


此标头可视为 'To:' 字段的扩展，用于指定额外的收件人。在这种情况下，发送给收件人的电子邮件副本会在邮件中显示收件人的地址。如果您希望将邮件抄送给许多人且每个人都能看到其他收件人，这很有用；与上面的 Bcc 相对。此标头会出现在收到的电子邮件中。示例：Cc: gboyd@netcom.com

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getComments() {#getComments--}
```
public static HeaderType getComments()
```


这是在 RFC2822 中定义的自由格式标头字段。该标头用于在电子邮件的标头部分放置说明性文字。该字段可以包含任意文本。示例：Comments: Authenticated sender is someone@somedonmain.com。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getContentTransferEncoding() {#getContentTransferEncoding--}
```
public static HeaderType getContentTransferEncoding()
```


MIME 相关标头中的第三个。指示 MIME 消息体使用的编码方式。它与电子邮件的传递没有直接关系，但会影响 MIME 兼容的邮件程序如何解释消息内容。定义于 RFC2045。Content-Transfer-Encoding: 8bit Content-transfer-encoding: 7BIT Content-Transfer-Encoding: 7bit Content-Transfer-Encoding: base64 Content-Transfer-Encoding: quoted-printable

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getContentType() {#getContentType--}
```
public static HeaderType getContentType()
```


‘Content-Type’ 定义内容的格式（字符集等）。请注意，此标头的取值在 RFC1049 和 MIME（RFC2045）中有不同的定义。查找 MIME-version: 标头以了解 Content-Type 应根据 RFC1049 还是根据 MIME（RFC2045）解释。生成邮件时应使用 MIME 定义。历史上，Content-Type 字段最初在 RFC1049 中提出。在该规范中，Content-Type 并未像 RFC2045 那样区分类型和子类型。示例：Content-Type: text/plain; charset='us-ascii' Content-type: text/plain; charset=US-ASCII Content-Type: text/plain; charset='iso-8859-1' Content-Type: text/plain; charset=koi8-r Content-Type: text/plain; charset=unknown-8bit

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getDate() {#getDate--}
```
public static HeaderType getDate()
```


此标头指定日期（和时间），通常为邮件撰写并发送的日期。在 X.400 邮件系统中为邮件提交的时间。一些互联网邮件系统也使用邮件提交的日期。如果发送方的计算机省略了此标头，邮件服务器甚至路径上的其他机器可能会添加它。您可能不知道的是，‘Date:’ 行的信息来自发送方计算机的时间，可能设置不正确。此外，‘Date:’ 标头通常不表示邮件发送的时间，而仅表示撰写的时间。日期的格式为：3 个字符的星期（Sun - Sat），日期数字（1-31）dd，3 个字符的月份名称，4 位年份 yyyy，随后是时间（24 小时制）hh:mm:ss 和时区 zzz。时区（zzz）可以是 3 个字符的时区缩写，或相对于 UTC（协调世界时——旧格林威治标准时间）的本地时差（小时和分钟），‘-’ 表示西部，‘+’ 表示东部。目前似乎没有标准的时区定义。许多 UNIX 版本支持大量缩写，我找到的最完整列表是 GNU tar 手册中的 Timezone 项以及 Perl 日期处理模块 TIMEZONES 的文档。示例：Date: Tue, 9 Jan 2001 23:40:00 -0800 Date: Sun, 1 Apr 2001 22:52:04 EDT Date: Mon, 2 Apr 2001 16:02:19 +0200 Date: Fri, 30 Mar 2001 10:47:15 -0800

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getDispositionNotificationTo() {#getDispositionNotificationTo--}
```
public static HeaderType getDispositionNotificationTo()
```


当设置 DispositionNotificationTo 字段时，会请求 MDN（邮件投递通知）。收件人的邮件软件（Outlook、Eudora 等）可能会静默忽略此请求，或提示用户是否允许发送 MDN。无法保证‘回执’。DispositionNotificationTo 字段是请求回执（即 MDN 或邮件投递通知）的事实标准。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getFollowupTo() {#getFollowupTo--}
```
public static HeaderType getFollowupTo()
```


在 Usenet 新闻中使用，以指示对文章的后续讨论（=跟进）应发送到与被回复文章不同的一组新闻组。最常见的用法是文章发布到多个新闻组后，后续讨论仅在其中一个新闻组进行。定义于 RFC 1036: 2.2.3，未在电子邮件中标准化使用。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getFrom() {#getFrom--}
```
public static HeaderType getFrom()
```


此字段包含希望发送此消息的人员身份。消息创建过程应默认此字段为单个已验证的机器地址，以指示撰写消息的代理（人员、系统或进程）。如果未这样做，必须存在 'Sender:' 字段。如果 'From:' 字段已按此方式默认，则 'Sender:' 字段是可选的，并且与 'From:' 字段冗余。示例：From: 'Mr. Some One' someone@somedomain.com

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getImportance() {#getImportance--}
```
public static HeaderType getImportance()
```


获取重要性。

值：重要性。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getInReplyTo() {#getInReplyTo--}
```
public static HeaderType getInReplyTo()
```


指向此消息所回复的消息。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getMIMEVersion() {#getMIMEVersion--}
```
public static HeaderType getMIMEVersion()
```


指示此消息符合 MIME 标准格式，并指明使用的 MIME 版本。定义于 RFC 2045

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getMessageID() {#getMessageID--}
```
public static HeaderType getMessageID()
```


此消息的唯一标识。定义于 RFC 822: 4.6.1，RFC 1036: 2.1.5。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getNewsgroups() {#getNewsgroups--}
```
public static HeaderType getNewsgroups()
```


在 Usenet 新闻中：发布此文章的组（或多个组）。某些系统也在电子邮件中提供此头字段，尽管它在那里并未标准化。不幸的是，此头字段在电子邮件中可能出现三种不同且相互矛盾的含义：(a) 表示同时发送给电子邮件和 Usenet 新闻收件人的文章/消息的新闻组收件人。(b) 在发送给邮件到新闻网关的消息中，指示要发布的新闻组。(c) 在对新闻组中某篇文章的个人回复中，指示该讨论最初所在的新闻组。定义于 RFC 1036: 2.1.3，未标准化，且在电子邮件中使用存在争议。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReceived() {#getReceived--}
```
public static HeaderType getReceived()
```


消息经过的 MTA 路径追踪。定义于 RFC 822

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReferences() {#getReferences--}
```
public static HeaderType getReferences()
```


指向其他相关消息的引用。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReplyTo() {#getReplyTo--}
```
public static HeaderType getReplyTo()
```


此头字段用于指示发送者希望回复发送到何处。遗憾的是，这一点含糊不清，因为存在不同类型的回复，发送者可能希望它们发送到不同的地址。特别是，个人回复仅针对单个人，而群组回复则面向阅读被回复消息的全部人员（通常是邮件列表，由于语法不同，新闻组名称不能出现在此处，请参见 'FollowupTo'）。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReturnPath() {#getReturnPath--}
```
public static HeaderType getReturnPath()
```


在消息离开使用 'MAIL FROM' 的 SMTP 环境进行最终投递时，用于传递 MAIL FROM 信封属性中的信息。///

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReturnReceiptTo() {#getReturnReceiptTo--}
```
public static HeaderType getReturnReceiptTo()
```


发送者可以通过包含此头字段请求回执。回执会发送到电子邮件的 Return-Path 地址，而不是 Return-Receipt-To 头字段中指定的地址。此头字段非标准，且大多不受支持。请改用 Disposition-Notification-To。即使受支持，也不能保证一定会收到回执。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getSender() {#getSender--}
```
public static HeaderType getSender()
```


提交消息到网络的人员或代理，如果与 From: 标头字段显示的不同。应根据 RFC 822 进行身份验证，但具体哪种身份验证方式尚不明确。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getSensitivity() {#getSensitivity--}
```
public static HeaderType getSensitivity()
```


获取敏感度。

值：敏感度。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getSubject() {#getSubject--}
```
public static HeaderType getSubject()
```


标题、标题行、主题。通常用作对其他消息进行回复或评论的线程指示器。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getTo() {#getTo--}
```
public static HeaderType getTo()
```


主要收件人。例如：To: someone@somedomain.com

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getXConfirmReadingTo() {#getXConfirmReadingTo--}
```
public static HeaderType getXConfirmReadingTo()
```


此标头请求在消息收到或阅读时发送自动确认通知。通常会被忽略；可能有某些软件会对此进行处理。

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getXMailer() {#getXMailer--}
```
public static HeaderType getXMailer()
```


关于发件人客户端软件的信息。例如：X-Mailer: Aspose.Email

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### hashCode() {#hashCode--}
```
public int hashCode()
```


作为特定类型的哈希函数。

**Returns:**
int - 当前 Object 的哈希码。
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```


返回表示当前 Object 的 String。

**Returns:**
java.lang.String - 表示当前 Object 的 String。
### toString(HeaderType type) {#toString-com.aspose.email.HeaderType-}
```
public static String toString(HeaderType type)
```


执行从 [HeaderType](../../com.aspose.email/headertype) 到 String 的隐式转换。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| type | [HeaderType](../../com.aspose.email/headertype) | 要转换的 'HeaderType' 对象。 |

**Returns:**
java.lang.String - 转换的结果。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

