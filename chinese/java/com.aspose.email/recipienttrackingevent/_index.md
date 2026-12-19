---
title: "RecipientTrackingEvent"
second_title: "Aspose.Email for Java API 参考"
description: "表示跟踪报告中特定事件的详细信息。"
type: docs
weight: 618
url: /zh/java/com.aspose.email/recipienttrackingevent/
---

**Inheritance:**
java.lang.Object
```
public final class RecipientTrackingEvent
```

表示跟踪报告中特定事件的详细信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBccRecipient()](#getBccRecipient--) | 获取一个值，指示收件人是否被标记为密件抄送 (BCC) 收件人。 |
| [getClass()](#getClass--) |  |
| [getDate()](#getDate--) | 获取事件发生的时间。 |
| [getDeliveryStatus()](#getDeliveryStatus--) | 获取消息的状态。 |
| [getEventData()](#getEventData--) | 获取与事件的处理步骤关联的数据。 |
| [getEventDescription()](#getEventDescription--) | 获取事件的处理步骤 |
| [getHiddenRecipient()](#getHiddenRecipient--) | 获取一个值，指示收件人是否由组织策略添加，该策略应对非特权用户隐藏 |
| [getInternalIdentifier()](#getInternalIdentifier--) | 获取事件的整数值。 |
| [getRecipient()](#getRecipient--) | 获取事件发生的收件人。 |
| [getServer()](#getServer--) | 获取事件发生的物理服务器。 |
| [getUniquePathId()](#getUniquePathId--) | 获取每个路径不同的字符串。 |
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
### getBccRecipient() {#getBccRecipient--}
```
public final boolean getBccRecipient()
```


获取一个值，指示收件人是否被标记为密件抄送 (BCC) 收件人。

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDate() {#getDate--}
```
public final Date getDate()
```


获取事件发生的时间。

**Returns:**
java.util.Date
### getDeliveryStatus() {#getDeliveryStatus--}
```
public final String getDeliveryStatus()
```


获取消息的状态。

**Returns:**
java.lang.String
### getEventData() {#getEventData--}
```
public final System.Collections.Specialized.StringCollection getEventData()
```


获取与事件的处理步骤关联的数据。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getEventDescription() {#getEventDescription--}
```
public final String getEventDescription()
```


获取事件的处理步骤

**Returns:**
java.lang.String
### getHiddenRecipient() {#getHiddenRecipient--}
```
public final boolean getHiddenRecipient()
```


获取一个值，指示收件人是否由组织策略添加，该策略应对非特权用户隐藏

**Returns:**
boolean
### getInternalIdentifier() {#getInternalIdentifier--}
```
public final int getInternalIdentifier()
```


获取事件的整数值。

**Returns:**
int
### getRecipient() {#getRecipient--}
```
public final MailAddress getRecipient()
```


获取事件发生的收件人。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getServer() {#getServer--}
```
public final String getServer()
```


获取事件发生的物理服务器。

**Returns:**
java.lang.String
### getUniquePathId() {#getUniquePathId--}
```
public final String getUniquePathId()
```


获取每个路径不同的字符串。

**Returns:**
java.lang.String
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

