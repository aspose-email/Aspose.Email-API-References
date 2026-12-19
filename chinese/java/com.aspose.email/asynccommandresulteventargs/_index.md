---
title: "AsyncCommandResultEventArgs"
second_title: "Aspose.Email for Java API 参考"
description: "包含事件数据。"
type: docs
weight: 64
url: /zh/java/com.aspose.email/asynccommandresulteventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class AsyncCommandResultEventArgs extends System.EventArgs
```

[AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) is containing event data.
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [AsyncCommandResultEventArgs()](#AsyncCommandResultEventArgs--) | 初始化一个新的 [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) 类的实例。 |
| [AsyncCommandResultEventArgs(int result)](#AsyncCommandResultEventArgs-int-) | 初始化一个新的 [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) 类的实例。 |
| [AsyncCommandResultEventArgs(int result, Throwable error)](#AsyncCommandResultEventArgs-int-java.lang.Throwable-) | 初始化一个新的 [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) 类的实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [Empty](#Empty) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getError()](#getError--) | 操作错误 |
| [getResult()](#getResult--) | 操作状态 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AsyncCommandResultEventArgs() {#AsyncCommandResultEventArgs--}
```
public AsyncCommandResultEventArgs()
```


初始化一个新的 [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) 类的实例。

### AsyncCommandResultEventArgs(int result) {#AsyncCommandResultEventArgs-int-}
```
public AsyncCommandResultEventArgs(int result)
```


初始化一个新的 [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 结果 | int | 包含操作结果 |

### AsyncCommandResultEventArgs(int result, Throwable error) {#AsyncCommandResultEventArgs-int-java.lang.Throwable-}
```
public AsyncCommandResultEventArgs(int result, Throwable error)
```


初始化一个新的 [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 结果 | int | 包含操作状态 |
| 错误 | java.lang.Throwable | 包含操作错误 |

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
### getError() {#getError--}
```
public final Throwable getError()
```


操作错误

**Returns:**
java.lang.Throwable
### getResult() {#getResult--}
```
public final int getResult()
```


操作状态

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

