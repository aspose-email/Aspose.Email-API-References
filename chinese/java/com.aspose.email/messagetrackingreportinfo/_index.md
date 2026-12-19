---
title: "MessageTrackingReportInfo"
second_title: "Aspose.Email for Java API 参考"
description: "表示使用 FindMessageTrackingReport 找到的关于消息的信息。"
type: docs
weight: 533
url: /zh/java/com.aspose.email/messagetrackingreportinfo/
---

**Inheritance:**
java.lang.Object
```
public final class MessageTrackingReportInfo
```

表示使用 FindMessageTrackingReport 找到的关于消息的信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMessageTrackingReportId()](#getMessageTrackingReportId--) | 获取指定消息的值，包括其 message-id、找到该消息的组织、提交该消息的服务器以及唯一标识该消息的内部 ID。 |
| [getPreviousHopServer()](#getPreviousHopServer--) | 获取先前的服务器名称（如果可用），该服务器提交了该消息。 |
| [getRecipients()](#getRecipients--) | 获取已找到的消息的收件人的电子邮件地址。 |
| [getSender()](#getSender--) | 获取已找到的消息的发件人的电子邮件地址。 |
| [getSubject()](#getSubject--) | 获取已找到的消息的主题。 |
| [getSubmittedTime()](#getSubmittedTime--) | 获取消息进入服务器的时间。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getMessageTrackingReportId() {#getMessageTrackingReportId--}
```
public final String getMessageTrackingReportId()
```


获取指定消息的值，包括其 message-id、找到该消息的组织、提交该消息的服务器以及唯一标识该消息的内部 ID。

**Returns:**
java.lang.String
### getPreviousHopServer() {#getPreviousHopServer--}
```
public final String getPreviousHopServer()
```


获取先前的服务器名称（如果可用），该服务器提交了该消息。

**Returns:**
java.lang.String
### getRecipients() {#getRecipients--}
```
public final MailAddressCollection getRecipients()
```


获取已找到的消息的收件人的电子邮件地址。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


获取已找到的消息的发件人的电子邮件地址。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSubject() {#getSubject--}
```
public final String getSubject()
```


获取已找到的消息的主题。

**Returns:**
java.lang.String
### getSubmittedTime() {#getSubmittedTime--}
```
public final Date getSubmittedTime()
```


获取消息进入服务器的时间。

**Returns:**
java.util.Date
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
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




**Returns:**
java.lang.String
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

