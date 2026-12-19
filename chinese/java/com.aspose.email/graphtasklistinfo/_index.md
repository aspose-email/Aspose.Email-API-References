---
title: "GraphTaskListInfo"
second_title: "Aspose.Email for Java API 参考"
description: "表示关于 TaskList 的信息。"
type: docs
weight: 301
url: /zh/java/com.aspose.email/graphtasklistinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseRestObject](../../com.aspose.email/baserestobject)
```
public class GraphTaskListInfo extends BaseRestObject
```

表示关于 TaskList 的信息。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDisplayName()](#getDisplayName--) | 获取或设置 TaskList 的名称。 |
| [getItemId()](#getItemId--) | 任务列表的标识符，在用户的邮箱中唯一。 |
| [getProperties()](#getProperties--) | 获取 MAPI 属性。 |
| [getWellknownName()](#getWellknownName--) | 属性指示如果给定列表是已知列表时的列表名称。 |
| [hashCode()](#hashCode--) |  |
| [isOwner()](#isOwner--) | 如果用户是给定任务列表的所有者，则为 True。 |
| [isShared()](#isShared--) | 如果任务列表与其他用户共享，则为 True。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 获取或设置 TaskList 的名称。 |
| [setOwner(boolean value)](#setOwner-boolean-) | 如果用户是给定任务列表的所有者，则为 True。 |
| [setShared(boolean value)](#setShared-boolean-) | 如果任务列表与其他用户共享，则为 True。 |
| [setWellknownName(int value)](#setWellknownName-int-) | 属性指示如果给定列表是已知列表时的列表名称。 |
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
### getDisplayName() {#getDisplayName--}
```
public String getDisplayName()
```


获取或设置 TaskList 的名称。

**Returns:**
java.lang.String
### getItemId() {#getItemId--}
```
public String getItemId()
```


任务列表的标识符，在用户的邮箱中唯一。

值：条目 ID 字符串。

**Returns:**
java.lang.String
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取 MAPI 属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getWellknownName() {#getWellknownName--}
```
public final int getWellknownName()
```


属性指示列表名称（如果给定列表是已知列表）。可能的值有：none、defaultList、flaggedEmails、unknownFutureValue。

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isOwner() {#isOwner--}
```
public final boolean isOwner()
```


如果用户是给定任务列表的所有者，则为 True。

**Returns:**
boolean
### isShared() {#isShared--}
```
public final boolean isShared()
```


如果任务列表与其他用户共享，则为 True。

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public void setDisplayName(String value)
```


获取或设置 TaskList 的名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setOwner(boolean value) {#setOwner-boolean-}
```
public final void setOwner(boolean value)
```


如果用户是给定任务列表的所有者，则为 True。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setShared(boolean value) {#setShared-boolean-}
```
public final void setShared(boolean value)
```


如果任务列表与其他用户共享，则为 True。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setWellknownName(int value) {#setWellknownName-int-}
```
public final void setWellknownName(int value)
```


属性指示列表名称（如果给定列表是已知列表）。可能的值有：none、defaultList、flaggedEmails、unknownFutureValue。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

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

