---
title: "ResourceHtmlRenderingEventArgs"
second_title: "Aspose.Email for Java API 参考"
description: "表示 ResourceHtmlRendering 事件的附加参数。"
type: docs
weight: 636
url: /zh/java/com.aspose.email/resourcehtmlrenderingeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ResourceHtmlRenderingEventArgs extends System.EventArgs
```

表示 ResourceHtmlRendering 事件的附加参数。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ResourceHtmlRenderingEventArgs()](#ResourceHtmlRenderingEventArgs--) |  |
## 字段

| 字段 | 描述 |
| --- | --- |
| [Empty](#Empty) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCaption()](#getCaption--) | 资源的标题。 |
| [getClass()](#getClass--) |  |
| [getException()](#getException--) | 渲染异常。 |
| [getPathToResourceFile()](#getPathToResourceFile--) | 资源文件路径。 |
| [getResourceStream()](#getResourceStream--) | 包含资源的流。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCaption(String value)](#setCaption-java.lang.String-) | 资源的标题。 |
| [setException(Exception value)](#setException-java.lang.Exception-) | 渲染异常。 |
| [setPathToResourceFile(String value)](#setPathToResourceFile-java.lang.String-) | 资源文件路径。 |
| [setResourceStream(InputStream value)](#setResourceStream-java.io.InputStream-) | 包含资源的流。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ResourceHtmlRenderingEventArgs() {#ResourceHtmlRenderingEventArgs--}
```
public ResourceHtmlRenderingEventArgs()
```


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
### getCaption() {#getCaption--}
```
public final String getCaption()
```


资源的标题。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getException() {#getException--}
```
public final Exception getException()
```


渲染异常。

**Returns:**
java.lang.Exception
### getPathToResourceFile() {#getPathToResourceFile--}
```
public final String getPathToResourceFile()
```


资源文件路径。

**Returns:**
java.lang.String
### getResourceStream() {#getResourceStream--}
```
public final InputStream getResourceStream()
```


包含资源的流。如果 ResourceRenderingMode 为 EmbedIntoHtml，则此流将嵌入输出的 html，对于其他类型的 ResourceRenderingMode，此属性无效。

**Returns:**
java.io.InputStream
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




### setCaption(String value) {#setCaption-java.lang.String-}
```
public final void setCaption(String value)
```


资源的标题。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setException(Exception value) {#setException-java.lang.Exception-}
```
public final void setException(Exception value)
```


渲染异常。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.Exception |  |

### setPathToResourceFile(String value) {#setPathToResourceFile-java.lang.String-}
```
public final void setPathToResourceFile(String value)
```


资源文件路径。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setResourceStream(InputStream value) {#setResourceStream-java.io.InputStream-}
```
public final void setResourceStream(InputStream value)
```


包含资源的流。如果 ResourceRenderingMode 为 EmbedIntoHtml，则此流将嵌入输出的 html，对于其他类型的 ResourceRenderingMode，此属性无效。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.io.InputStream |  |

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

