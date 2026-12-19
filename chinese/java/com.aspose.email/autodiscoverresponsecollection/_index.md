---
title: "AutodiscoverResponseCollection"
second_title: "Aspose.Email for Java API 参考"
description: "表示对 Autodiscover 服务调用的响应集合。"
type: docs
weight: 74
url: /zh/java/com.aspose.email/autodiscoverresponsecollection/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AutodiscoverResponse](../../com.aspose.email/autodiscoverresponse)

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable
```
public abstract class AutodiscoverResponseCollection<TResponse> extends AutodiscoverResponse implements System.Collections.Generic.IGenericEnumerable<TResponse>
```

表示对 Autodiscover 服务调用的响应集合。

TResponse : 集合中响应的类型。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | 获取集合中响应的数量。 |
| [getErrorCode()](#getErrorCode--) | 获取服务返回的错误代码。 |
| [getErrorMessage()](#getErrorMessage--) | 获取服务返回的错误信息。 |
| [get_Item(int index)](#get-Item-int-) | 获取指定索引处的响应。 |
| [hashCode()](#hashCode--) |  |
| [iterator()](#iterator--) | 获取一个枚举器，用于遍历集合的元素。 |
| [iterator_()](#iterator---) | 获取一个枚举器，用于遍历集合的元素。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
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
### getCount() {#getCount--}
```
public final int getCount()
```


获取集合中响应的数量。

**Returns:**
int
### getErrorCode() {#getErrorCode--}
```
public final int getErrorCode()
```


获取服务返回的错误代码。

**Returns:**
int
### getErrorMessage() {#getErrorMessage--}
```
public final String getErrorMessage()
```


获取服务返回的错误信息。

值：错误信息。

**Returns:**
java.lang.String
### get_Item(int index) {#get-Item-int-}
```
public final TResponse get_Item(int index)
```


获取指定索引处的响应。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | int | 索引。 |

**Returns:**
TResponse
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<TResponse> iterator()
```


获取一个枚举器，用于遍历集合的元素。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<TResponse> - 集合的 IEnumerator。
### iterator_() {#iterator---}
```
public final System.Collections.IEnumerator iterator_()
```


获取一个枚举器，用于遍历集合的元素。

**Returns:**
com.aspose.ms.System.Collections.IEnumerator - 集合的 IEnumerator。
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

