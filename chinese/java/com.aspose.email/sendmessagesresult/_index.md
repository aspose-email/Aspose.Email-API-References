---
title: "SendMessagesResult"
second_title: "Aspose.Email for Java API 参考"
description: "包含带有消息的操作结果"
type: docs
weight: 661
url: /zh/java/com.aspose.email/sendmessagesresult/
---

**Inheritance:**
java.lang.Object
```
public class SendMessagesResult
```

包含带有消息的操作结果
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SendMessagesResult()](#SendMessagesResult--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFailed()](#getFailed--) | 获取已处理且出现错误的邮件消息 |
| [getNotHandled()](#getNotHandled--) | 获取未处理的邮件消息 |
| [getSucceeded()](#getSucceeded--) | 获取已成功处理的邮件消息 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SendMessagesResult() {#SendMessagesResult--}
```
public SendMessagesResult()
```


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
### getFailed() {#getFailed--}
```
public final System.Collections.Generic.Dictionary<MailMessage,Throwable> getFailed()
```


获取已处理且出现错误的邮件消息

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<com.aspose.email.MailMessage,java.lang.Throwable>
### getNotHandled() {#getNotHandled--}
```
public final List<MailMessage> getNotHandled()
```


获取未处理的邮件消息

**Returns:**
java.util.List<com.aspose.email.MailMessage>
### getSucceeded() {#getSucceeded--}
```
public final List<MailMessage> getSucceeded()
```


获取已成功处理的邮件消息

**Returns:**
java.util.List<com.aspose.email.MailMessage>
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

