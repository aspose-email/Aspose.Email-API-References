---
title: "MessageTrackingReport"
second_title: "Aspose.Email for Java API 参考"
description: "表示要包含在报告中的信息。"
type: docs
weight: 532
url: /zh/java/com.aspose.email/messagetrackingreport/
---

**Inheritance:**
java.lang.Object
```
public final class MessageTrackingReport
```

表示要包含在报告中的信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOriginalRecipients()](#getOriginalRecipients--) | 获取消息收件人的电子邮件地址。 |
| [getRecipientTrackingEvents()](#getRecipientTrackingEvents--) | 获取要报告的事件类型。 |
| [getSender()](#getSender--) | 获取消息发送者的电子邮件地址。 |
| [getSubject()](#getSubject--) | 获取消息的主题。 |
| [getSubmitTime()](#getSubmitTime--) | 获取消息发送到服务器的时间。 |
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
### getOriginalRecipients() {#getOriginalRecipients--}
```
public final MailAddressCollection getOriginalRecipients()
```


获取消息收件人的电子邮件地址。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getRecipientTrackingEvents() {#getRecipientTrackingEvents--}
```
public final RecipientTrackingEvent[] getRecipientTrackingEvents()
```


获取要报告的事件类型。

**Returns:**
com.aspose.email.RecipientTrackingEvent[]
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


获取消息发送者的电子邮件地址。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSubject() {#getSubject--}
```
public final String getSubject()
```


获取消息的主题。

**Returns:**
java.lang.String
### getSubmitTime() {#getSubmitTime--}
```
public final Date getSubmitTime()
```


获取消息发送到服务器的时间。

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

