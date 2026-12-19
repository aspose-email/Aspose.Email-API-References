---
title: "CommandStatus"
second_title: "Aspose.Email for Java API 参考"
description: "指示操作的结果。"
type: docs
weight: 110
url: /zh/java/com.aspose.email/commandstatus/
---

**Inheritance:**
java.lang.Object
```
public class CommandStatus
```

指示操作的结果。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [CommandStatus(int statusCode, String description)](#CommandStatus-int-java.lang.String-) | 初始化 Status 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | 确定指定的对象是否等于当前对象。 |
| [getClass()](#getClass--) |  |
| [getDescription()](#getDescription--) | 包含状态描述 |
| [getStatusCode()](#getStatusCode--) | 包含状态代码 |
| [hashCode()](#hashCode--) | 作为特定类型的哈希函数。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CommandStatus(int statusCode, String description) {#CommandStatus-int-java.lang.String-}
```
public CommandStatus(int statusCode, String description)
```


初始化 Status 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| statusCode | int | 包含状态代码 |
| 描述 | java.lang.String | 包含状态描述 |

### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


确定指定的对象是否等于当前对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与当前对象比较的对象。 |

**Returns:**
boolean - 如果指定的对象等于当前对象，则为 true；否则为 false。
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDescription() {#getDescription--}
```
public String getDescription()
```


包含状态描述

**Returns:**
java.lang.String
### getStatusCode() {#getStatusCode--}
```
public int getStatusCode()
```


包含状态代码

**Returns:**
int
### hashCode() {#hashCode--}
```
public int hashCode()
```


作为特定类型的哈希函数。

**Returns:**
int - 当前 Object 的哈希码。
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

