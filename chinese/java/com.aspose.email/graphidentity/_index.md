---
title: "GraphIdentity"
second_title: "Aspose.Email for Java API 参考"
description: "... Identity 资源表示一个行为者的身份。"
type: docs
weight: 289
url: /zh/java/com.aspose.email/graphidentity/
---

**Inheritance:**
java.lang.Object
```
public class GraphIdentity
```

[...][] The Identity resource represents an identity of an actor. For example, an actor can be a user, device, or application.


[...]: https://docs.microsoft.com/en-us/graph/api/resources/identity?view=graph-rest-1.0
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [GraphIdentity()](#GraphIdentity--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDisplayName()](#getDisplayName--) | 身份的显示名称。 |
| [getId()](#getId--) | 身份的唯一标识符。 |
| [getThumbnails()](#getThumbnails--) | ThumbnailSet 资源是一个键控的缩略图资源集合。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 身份的显示名称。 |
| [setId(String value)](#setId-java.lang.String-) | 身份的唯一标识符。 |
| [setThumbnails(GraphThumbnailSet value)](#setThumbnails-com.aspose.email.GraphThumbnailSet-) | ThumbnailSet 资源是一个键控的缩略图资源集合。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphIdentity() {#GraphIdentity--}
```
public GraphIdentity()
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
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


身份的显示名称。请注意，这可能并不总是可用或是最新的。例如，如果用户更改了他们的显示名称，API 可能会在后续响应中显示新值，但在使用 delta 时，与该用户关联的项目不会显示为已更改。

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


身份的唯一标识符。

**Returns:**
java.lang.String
### getThumbnails() {#getThumbnails--}
```
public final GraphThumbnailSet getThumbnails()
```


ThumbnailSet 资源是一个键控的缩略图资源集合。

**Returns:**
[GraphThumbnailSet](../../com.aspose.email/graphthumbnailset)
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




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


身份的显示名称。请注意，这可能并不总是可用或是最新的。例如，如果用户更改了他们的显示名称，API 可能会在后续响应中显示新值，但在使用 delta 时，与该用户关联的项目不会显示为已更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setId(String value) {#setId-java.lang.String-}
```
public final void setId(String value)
```


身份的唯一标识符。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setThumbnails(GraphThumbnailSet value) {#setThumbnails-com.aspose.email.GraphThumbnailSet-}
```
public final void setThumbnails(GraphThumbnailSet value)
```


ThumbnailSet 资源是一个键控的缩略图资源集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [GraphThumbnailSet](../../com.aspose.email/graphthumbnailset) |  |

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

