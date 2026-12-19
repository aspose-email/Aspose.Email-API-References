---
title: "ServerNotificationEventArgs"
second_title: "Aspose.Email for Java API 参考"
description: "包含服务器通知的事件数据。"
type: docs
weight: 666
url: /zh/java/com.aspose.email/servernotificationeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ServerNotificationEventArgs extends System.EventArgs
```

包含服务器通知的事件数据。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ServerNotificationEventArgs(int folder, int eventTypes)](#ServerNotificationEventArgs-int-int-) | 初始化一个新的 [ServerNotificationEventArgs](../../com.aspose.email/servernotificationeventargs) 类实例 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [Empty](#Empty) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEventTypes()](#getEventTypes--) | 指定事件类型 |
| [getFolder()](#getFolder--) | 指定已知的 Exchange 服务器文件夹。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ServerNotificationEventArgs(int folder, int eventTypes) {#ServerNotificationEventArgs-int-int-}
```
public ServerNotificationEventArgs(int folder, int eventTypes)
```


初始化一个新的 [ServerNotificationEventArgs](../../com.aspose.email/servernotificationeventargs) 类实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | int | 指定已知的 Exchange 服务器文件夹。 |
| eventTypes | int | 指定事件类型 |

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
### getEventTypes() {#getEventTypes--}
```
public final int getEventTypes()
```


指定事件类型

**Returns:**
int
### getFolder() {#getFolder--}
```
public final int getFolder()
```


指定已知的 Exchange 服务器文件夹。

**Returns:**
int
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

