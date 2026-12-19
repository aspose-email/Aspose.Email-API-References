---
title: "GraphOnenoteOperation"
second_title: "Aspose.Email for Java API 参考"
description: "某些长时间运行的 OneNote 操作的状态。"
type: docs
weight: 298
url: /zh/java/com.aspose.email/graphonenoteoperation/
---

**Inheritance:**
java.lang.Object
```
public class GraphOnenoteOperation
```

某些长时间运行的 OneNote 操作的状态。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [GraphOnenoteOperation()](#GraphOnenoteOperation--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCreatedDateTime()](#getCreatedDateTime--) | 操作的开始时间。 |
| [getError()](#getError--) | 操作返回的错误。 |
| [getId()](#getId--) | 操作 ID。 |
| [getLastActionDateTime()](#getLastActionDateTime--) | 操作的上一次操作时间。 |
| [getPercentComplete()](#getPercentComplete--) | 如果操作仍在运行状态，则表示操作完成的百分比 |
| [getResourceId()](#getResourceId--) | 资源 ID。 |
| [getResourceLocation()](#getResourceLocation--) | 对象的资源 URI。 |
| [getStatus()](#getStatus--) | 操作的当前状态：notstarted、running、completed、failed |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphOnenoteOperation() {#GraphOnenoteOperation--}
```
public GraphOnenoteOperation()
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
### getCreatedDateTime() {#getCreatedDateTime--}
```
public final System.DateTimeOffset getCreatedDateTime()
```


操作的开始时间。

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getError() {#getError--}
```
public final String getError()
```


操作返回的错误。

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


操作 ID。只读。

**Returns:**
java.lang.String
### getLastActionDateTime() {#getLastActionDateTime--}
```
public final System.DateTimeOffset getLastActionDateTime()
```


操作的上一次操作时间。

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getPercentComplete() {#getPercentComplete--}
```
public final String getPercentComplete()
```


如果操作仍在运行状态，则表示操作完成的百分比

**Returns:**
java.lang.String
### getResourceId() {#getResourceId--}
```
public final String getResourceId()
```


资源 ID。

**Returns:**
java.lang.String
### getResourceLocation() {#getResourceLocation--}
```
public final String getResourceLocation()
```


对象的资源 URI。例如，复制的页面或章节的资源 URI。

**Returns:**
java.lang.String
### getStatus() {#getStatus--}
```
public final String getStatus()
```


操作的当前状态：notstarted、running、completed、failed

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

