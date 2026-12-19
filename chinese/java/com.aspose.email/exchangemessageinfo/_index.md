---
title: "ExchangeMessageInfo"
second_title: "Aspose.Email for Java API 参考"
description: "ExchangeMessageInfo 表示从 Exchange 存储获取的电子邮件信息。"
type: docs
weight: 223
url: /zh/java/com.aspose.email/exchangemessageinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MessageInfoBase](../../com.aspose.email/messageinfobase)
```
public abstract class ExchangeMessageInfo extends MessageInfoBase
```

ExchangeMessageInfo 表示从 Exchange 存储获取的电子邮件信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | 执行与释放、释放或重置非托管资源相关的任务。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAttachments()](#getAttachments--) | 获取邮件附件。 |
| [getBcc()](#getBcc--) | 获取电子邮件的密件抄送。 |
| [getCC()](#getCC--) | 获取电子邮件的抄送。 |
| [getClass()](#getClass--) |  |
| [getDate()](#getDate--) | 起始日期指定了消息创建者指示消息已完成并准备进入邮件投递系统的日期和时间。 |
| [getFrom()](#getFrom--) | 获取此消息的作者列表。 |
| [getHeaders()](#getHeaders--) | 获取电子邮件的标头。 |
| [getInternalDate()](#getInternalDate--) | 服务器上消息的内部日期和时间。 |
| [getListUnsubscribe()](#getListUnsubscribe--) | List-Unsubscribe 字段描述了（最好使用 mail）直接取消订阅用户的命令（将其从列表中移除）。 |
| [getMessageClass()](#getMessageClass--) | 获取表示消息类的字符串。 |
| [getMessageId()](#getMessageId--) | 获取消息 ID。 |
| [getMessageInfoType()](#getMessageInfoType--) | 获取消息的类型 |
| [getProperties()](#getProperties--) | 获取一个 mapi 属性。 |
| [getReplyTo()](#getReplyTo--) | 获取应对本消息进行回复的地址列表。 |
| [getSender()](#getSender--) | 获取本消息的发件人。 |
| [getSize()](#getSize--) | 获取电子邮件消息的大小。 |
| [getSubject()](#getSubject--) | 获取电子邮件消息的主题。 |
| [getTo()](#getTo--) | 获取电子邮件消息的收件人。 |
| [getUniqueUri()](#getUniqueUri--) | 获取消息的唯一 URI。 |
| [hasAttachments()](#hasAttachments--) | 获取指示消息是否包含至少一个附件的值。 |
| [hashCode()](#hashCode--) |  |
| [isRead()](#isRead--) | 获取指示消息是否已被读取的值 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### dispose() {#dispose--}
```
public void dispose()
```


执行与释放、释放或重置非托管资源相关的任务。

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAttachments() {#getAttachments--}
```
public ExchangeAttachmentInfoCollection getAttachments()
```


获取邮件附件。

**Returns:**
[ExchangeAttachmentInfoCollection](../../com.aspose.email/exchangeattachmentinfocollection)
### getBcc() {#getBcc--}
```
public MailAddressCollection getBcc()
```


获取电子邮件的密件抄送。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getCC() {#getCC--}
```
public MailAddressCollection getCC()
```


获取电子邮件的抄送。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDate() {#getDate--}
```
public Date getDate()
```


起始日期指定了消息创建者标记消息已完成并准备进入邮件投递系统的日期和时间。例如，这可能是用户在应用程序中点击 “send” 或 “submit” 按钮的时间。无论如何，它并非用于表示消息实际传输的时间，而是表示人类或其他消息创建者将消息置于最终形式、准备传输的时间。（例如，未连接网络的便携电脑用户可能会将消息排队等待投递。起始日期应包含用户排队发送消息的日期和时间，而不是用户连接网络发送消息的时间。）

**Returns:**
java.util.Date
### getFrom() {#getFrom--}
```
public final MailAddress getFrom()
```


获取此消息的作者列表。

值：此消息的作者列表。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getHeaders() {#getHeaders--}
```
public final HeaderCollection getHeaders()
```


获取电子邮件的标头。

值：标头。

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection)
### getInternalDate() {#getInternalDate--}
```
public Date getInternalDate()
```


服务器上消息的内部日期和时间。这不是 [RFC-2822] 头部中的日期和时间，而是反映消息何时被接收的日期和时间。- 对于通过 [SMTP] 投递的消息，这应当是根据 [SMTP] 定义的消息最终投递的日期和时间。- 对于通过 IMAP4rev1 COPY 命令投递的消息，这应当是源消息的内部日期和时间。- 对于通过 IMAP4rev1 APPEND 命令投递的消息，这应当是 APPEND 命令描述中指定的日期和时间。- 其他所有情况均由实现决定。

**Returns:**
java.util.Date
### getListUnsubscribe() {#getListUnsubscribe--}
```
public final String getListUnsubscribe()
```


List-Unsubscribe 字段描述了（最好使用 mail）直接取消订阅用户的命令（将其从列表中移除）。欲了解更多详情，请访问 https://tools.ietf.org/html/rfc2369

**Returns:**
java.lang.String
### getMessageClass() {#getMessageClass--}
```
public String getMessageClass()
```


获取表示消息类的字符串。该属性对应于 PidTagMessageClass MAPI 属性。

值：表示消息类的字符串。

**Returns:**
java.lang.String
### getMessageId() {#getMessageId--}
```
public final String getMessageId()
```


获取消息 ID。

值：消息 ID 字符串。

**Returns:**
java.lang.String
### getMessageInfoType() {#getMessageInfoType--}
```
public int getMessageInfoType()
```


获取消息的类型

**Returns:**
int
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取一个 mapi 属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getReplyTo() {#getReplyTo--}
```
public final MailAddressCollection getReplyTo()
```


获取应对本消息进行回复的地址列表。

值：地址列表。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


获取本消息的发件人。

值：本消息的发件人。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSize() {#getSize--}
```
public final long getSize()
```


获取电子邮件消息的大小。

值：电子邮件消息的大小。

**Returns:**
long
### getSubject() {#getSubject--}
```
public final String getSubject()
```


获取电子邮件消息的主题。

**Returns:**
java.lang.String
### getTo() {#getTo--}
```
public MailAddressCollection getTo()
```


获取电子邮件消息的收件人。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getUniqueUri() {#getUniqueUri--}
```
public String getUniqueUri()
```


获取消息的唯一 URI。Exchange Id 是指定电子邮件/文件夹组合的唯一标签。

值：表示唯一 URI 的字符串。

**Returns:**
java.lang.String
### hasAttachments() {#hasAttachments--}
```
public boolean hasAttachments()
```


获取指示消息是否包含至少一个附件的值。

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isRead() {#isRead--}
```
public boolean isRead()
```


获取指示消息是否已被读取的值

**Returns:**
boolean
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


表示当前对象的字符串。

**Returns:**
java.lang.String - 返回表示当前对象的字符串。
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

