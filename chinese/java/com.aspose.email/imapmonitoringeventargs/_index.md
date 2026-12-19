---
title: "ImapMonitoringEventArgs"
second_title: "Aspose.Email for Java API 参考"
description: "类包含监控事件数据。"
type: docs
weight: 338
url: /zh/java/com.aspose.email/imapmonitoringeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ImapMonitoringEventArgs extends System.EventArgs
```

类包含监控事件数据。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ImapMonitoringEventArgs(String folderName, ImapMessageInfo[] newMessages, ImapMessageInfo[] deletedMessages)](#ImapMonitoringEventArgs-java.lang.String-com.aspose.email.ImapMessageInfo---com.aspose.email.ImapMessageInfo---) | 初始化一个新的 [ImapMonitoringEventArgs](../../com.aspose.email/imapmonitoringeventargs) 类实例 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [Empty](#Empty) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeletedMessages()](#getDeletedMessages--) | 获取已删除的消息 |
| [getFolderName()](#getFolderName--) | 获取用于监视操作的指定文件夹。 |
| [getNewMessages()](#getNewMessages--) | 获取新消息 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImapMonitoringEventArgs(String folderName, ImapMessageInfo[] newMessages, ImapMessageInfo[] deletedMessages) {#ImapMonitoringEventArgs-java.lang.String-com.aspose.email.ImapMessageInfo---com.aspose.email.ImapMessageInfo---}
```
public ImapMonitoringEventArgs(String folderName, ImapMessageInfo[] newMessages, ImapMessageInfo[] deletedMessages)
```


初始化一个新的 [ImapMonitoringEventArgs](../../com.aspose.email/imapmonitoringeventargs) 类实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | java.lang.String | 用于监视操作的指定文件夹 |
| newMessages | [ImapMessageInfo\[\]](../../com.aspose.email/imapmessageinfo) | 包含有关新消息的信息 |
| deletedMessages | [ImapMessageInfo\[\]](../../com.aspose.email/imapmessageinfo) | 包含有关已删除的消息的信息 |

### Empty {#Empty}
```
public static final System.EventArgs Empty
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
### getDeletedMessages() {#getDeletedMessages--}
```
public final ImapMessageInfo[] getDeletedMessages()
```


获取已删除的消息

**Returns:**
com.aspose.email.ImapMessageInfo[]
### getFolderName() {#getFolderName--}
```
public final String getFolderName()
```


获取用于监视操作的指定文件夹。

**Returns:**
java.lang.String
### getNewMessages() {#getNewMessages--}
```
public final ImapMessageInfo[] getNewMessages()
```


获取新消息

**Returns:**
com.aspose.email.ImapMessageInfo[]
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

