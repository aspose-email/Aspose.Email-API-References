---
title: "ImapMessageInfo"
second_title: "Aspose.Email for Java API 参考"
description: "表示一个 Imap 消息对象。"
type: docs
weight: 333
url: /zh/java/com.aspose.email/imapmessageinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MessageInfoBase](../../com.aspose.email/messageinfobase)
```
public final class ImapMessageInfo extends MessageInfoBase
```

表示一个 Imap 消息对象。
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [containsKeyword(String flag)](#containsKeyword-java.lang.String-) | 获取一个值，指示 Flags 属性是否包含 Keyword 标志。 |
| [dispose()](#dispose--) | 执行与释放、释放或重置非托管资源相关的任务。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAnswered()](#getAnswered--) | 获取一个值，指示 Flags 属性是否包含 Answered 标志。 |
| [getBcc()](#getBcc--) | 获取电子邮件的密件抄送。 |
| [getCC()](#getCC--) | 获取电子邮件的抄送。 |
| [getClass()](#getClass--) |  |
| [getConversationId()](#getConversationId--) | 获取一个值，指示会话 ID。 |
| [getDate()](#getDate--) | 起始日期指定了消息创建者指示消息已完成并准备进入邮件投递系统的日期和时间。 |
| [getDeleted()](#getDeleted--) | 获取一个值，指示 Flags 属性是否包含 Deleted 标志。 |
| [getDraft()](#getDraft--) | 获取一个值，指示 Flags 属性是否包含 Draft 标志。 |
| [getExtraParameters()](#getExtraParameters--) | 获取消息的额外参数。 |
| [getFlagged()](#getFlagged--) | 获取一个值，指示 Flags 属性是否包含 Flagged 标志。 |
| [getFlags()](#getFlags--) | 获取邮件标志。 |
| [getFrom()](#getFrom--) | 获取此消息的作者列表。 |
| [getHeaders()](#getHeaders--) | 获取电子邮件的标头。 |
| [getInternalDate()](#getInternalDate--) | 服务器上消息的内部日期和时间。 |
| [getListUnsubscribe()](#getListUnsubscribe--) | List-Unsubscribe 字段描述了（最好使用 mail）直接取消订阅用户的命令（将其从列表中移除）。 |
| [getMessageId()](#getMessageId--) | 获取消息 ID。 |
| [getModificationSequence()](#getModificationSequence--) | 获取此消息的修改序列。 |
| [getParentFolder()](#getParentFolder--) | 获取消息的父文件夹 |
| [getProperties()](#getProperties--) | 获取一个 mapi 属性。 |
| [getRecent()](#getRecent--) | 获取一个值，指示 Flags 属性是否包含 Recent 标志。 |
| [getReplyTo()](#getReplyTo--) | 获取应对本消息进行回复的地址列表。 |
| [getSender()](#getSender--) | 获取本消息的发件人。 |
| [getSequenceNumber()](#getSequenceNumber--) | 获取消息序列号。 |
| [getSize()](#getSize--) | 获取电子邮件消息的大小。 |
| [getSubject()](#getSubject--) | 获取电子邮件消息的主题。 |
| [getTo()](#getTo--) | 获取电子邮件消息的收件人。 |
| [getUniqueId()](#getUniqueId--) | 获取消息唯一 ID。 |
| [hashCode()](#hashCode--) |  |
| [isRead()](#isRead--) | 获取一个值，指示 Flags 属性是否包含 Read 标志。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### containsKeyword(String flag) {#containsKeyword-java.lang.String-}
```
public final boolean containsKeyword(String flag)
```


获取一个值，指示 Flags 属性是否包含 Keyword 标志。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标志 | java.lang.String | Keyword 标志。 |

**Returns:**
boolean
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
### getAnswered() {#getAnswered--}
```
public final boolean getAnswered()
```


获取一个值，指示 Flags 属性是否包含 Answered 标志。

值：Answered 标志。

**Returns:**
boolean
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
### getConversationId() {#getConversationId--}
```
public final String getConversationId()
```


获取一个值，指示会话 ID。

**Returns:**
java.lang.String
### getDate() {#getDate--}
```
public Date getDate()
```


起始日期指定了消息创建者标记消息已完成并准备进入邮件投递系统的日期和时间。例如，这可能是用户在应用程序中点击 “send” 或 “submit” 按钮的时间。无论如何，它并非用于表示消息实际传输的时间，而是表示人类或其他消息创建者将消息置于最终形式、准备传输的时间。（例如，未连接网络的便携电脑用户可能会将消息排队等待投递。起始日期应包含用户排队发送消息的日期和时间，而不是用户连接网络发送消息的时间。）

**Returns:**
java.util.Date
### getDeleted() {#getDeleted--}
```
public final boolean getDeleted()
```


获取一个值，指示 Flags 属性是否包含 Deleted 标志。

值：已删除标志。

**Returns:**
boolean
### getDraft() {#getDraft--}
```
public final boolean getDraft()
```


获取一个值，指示 Flags 属性是否包含 Draft 标志。

值：草稿标志。

**Returns:**
boolean
### getExtraParameters() {#getExtraParameters--}
```
public final System.Collections.Generic.IGenericDictionary<String,String> getExtraParameters()
```


获取消息的额外参数。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.String,java.lang.String>
### getFlagged() {#getFlagged--}
```
public final boolean getFlagged()
```


获取一个值，指示 Flags 属性是否包含 Flagged 标志。

值：已标记标志。

**Returns:**
boolean
### getFlags() {#getFlags--}
```
public final ImapMessageFlags getFlags()
```


获取邮件标志。

值：消息标志。

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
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
public final Date getInternalDate()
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
### getMessageId() {#getMessageId--}
```
public final String getMessageId()
```


获取消息 ID。

值：消息 ID 字符串。

**Returns:**
java.lang.String
### getModificationSequence() {#getModificationSequence--}
```
public final long getModificationSequence()
```


获取此消息的修改序列。更多信息请参见：https://tools.ietf.org/html/rfc7162

**Returns:**
long
### getParentFolder() {#getParentFolder--}
```
public final String getParentFolder()
```


获取消息的父文件夹

**Returns:**
java.lang.String
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取一个 mapi 属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getRecent() {#getRecent--}
```
public final boolean getRecent()
```


获取一个值，指示 Flags 属性是否包含 Recent 标志。

值：最近标志。

**Returns:**
boolean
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
### getSequenceNumber() {#getSequenceNumber--}
```
public final int getSequenceNumber()
```


获取消息序列号。

值：序列号。

**Returns:**
int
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
### getUniqueId() {#getUniqueId--}
```
public final String getUniqueId()
```


获取消息唯一 ID。

值：唯一标识字符串。

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isRead() {#isRead--}
```
public final boolean isRead()
```


获取一个值，指示 Flags 属性是否包含 Read 标志。

值：已读标志。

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


返回表示当前对象的字符串。

**Returns:**
java.lang.String - 表示当前对象的字符串。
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

