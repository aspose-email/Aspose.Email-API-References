---
title: "MessageThreadResult"
second_title: "Aspose.Email for Java API 参考"
description: "包含 SORT 或 THREAD 方法的结果。更多信息请参见 https//tools.ietf.org/html/rfc5256"
type: docs
weight: 531
url: /zh/java/com.aspose.email/messagethreadresult/
---

**Inheritance:**
java.lang.Object
```
public final class MessageThreadResult
```

包含 SORT 或 THREAD 方法的结果。更多信息请参见：https://tools.ietf.org/html/rfc5256
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [MessageThreadResult()](#MessageThreadResult--) | 初始化 [MessageThreadResult](../../com.aspose.email/messagethreadresult) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getChildMessages()](#getChildMessages--) | 子消息。 |
| [getClass()](#getClass--) |  |
| [getConversationId()](#getConversationId--) | 消息线程标识符。 |
| [getSequenceNumber()](#getSequenceNumber--) | 获取消息序列号。 |
| [getUniqueId()](#getUniqueId--) | 获取消息唯一 ID。 |
| [getUseUId()](#getUseUId--) | 获取指示是否必须使用 UID 类型方法的值。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setConversationId(String value)](#setConversationId-java.lang.String-) | 消息线程标识符。 |
| [toString()](#toString--) | To String |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MessageThreadResult() {#MessageThreadResult--}
```
public MessageThreadResult()
```


初始化 [MessageThreadResult](../../com.aspose.email/messagethreadresult) 类的新实例。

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
### getChildMessages() {#getChildMessages--}
```
public final List<MessageThreadResult> getChildMessages()
```


子消息。

**Returns:**
java.util.List<com.aspose.email.MessageThreadResult>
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


消息线程标识符。

**Returns:**
java.lang.String
### getSequenceNumber() {#getSequenceNumber--}
```
public final int getSequenceNumber()
```


获取消息序列号。

**Returns:**
int
### getUniqueId() {#getUniqueId--}
```
public final String getUniqueId()
```


获取消息唯一 ID。

**Returns:**
java.lang.String
### getUseUId() {#getUseUId--}
```
public final boolean getUseUId()
```


获取指示是否必须使用 UID 类型方法的值。

**Returns:**
boolean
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




### setConversationId(String value) {#setConversationId-java.lang.String-}
```
public final void setConversationId(String value)
```


消息线程标识符。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```


To String

**Returns:**
java.lang.String -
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

