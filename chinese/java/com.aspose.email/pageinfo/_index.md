---
title: "PageInfo"
second_title: "Aspose.Email for Java API 参考"
description: "在使用分页方法时，包含有关检索页面的信息。"
type: docs
weight: 580
url: /zh/java/com.aspose.email/pageinfo/
---

**Inheritance:**
java.lang.Object
```
public class PageInfo
```

在使用分页方法时，包含有关检索页面的信息。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PageInfo(int itemsPerPage)](#PageInfo-int-) | 初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。 |
| [PageInfo(int itemsPerPage, int offset)](#PageInfo-int-int-) | 初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。 |
| [PageInfo(int totalCount, int itemsPerPage, int offset, boolean lastPage)](#PageInfo-int-int-int-boolean-) | 初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。 |
| [PageInfo(int totalCount, int itemsPerPage, int offset, int absoluteOffset, boolean lastPage)](#PageInfo-int-int-int-int-boolean-) | 初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAbsoluteOffset()](#getAbsoluteOffset--) | 获取添加到页面起始索引的额外偏移量。 |
| [getClass()](#getClass--) |  |
| [getItemsPerPage()](#getItemsPerPage--) | 页面中的项目数量 |
| [getLastPage()](#getLastPage--) | 指示当前页面是否是视图中的最后一页。 |
| [getNextPage()](#getNextPage--) | 下一页的信息，如果当前页面是最后一页则为 null |
| [getPageOffset()](#getPageOffset--) | 获取页面的偏移量 |
| [getTotalCount()](#getTotalCount--) | 获取视图中项目的总数 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAbsoluteOffset(int value)](#setAbsoluteOffset-int-) | 获取添加到页面起始索引的额外偏移量。 |
| [setItemsPerPage(int value)](#setItemsPerPage-int-) | 页面中的项目数量 |
| [setLastPage(boolean value)](#setLastPage-boolean-) | 指示当前页面是否是视图中的最后一页。 |
| [setPageOffset(int value)](#setPageOffset-int-) | 获取页面的偏移量 |
| [setTotalCount(int value)](#setTotalCount-int-) | 获取视图中项目的总数 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PageInfo(int itemsPerPage) {#PageInfo-int-}
```
public PageInfo(int itemsPerPage)
```


初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | int | 页面中的项目数量 |

### PageInfo(int itemsPerPage, int offset) {#PageInfo-int-int-}
```
public PageInfo(int itemsPerPage, int offset)
```


初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | int | 页面中的项目数量 |
| 偏移量 | int | 页面视图中的偏移量 |

### PageInfo(int totalCount, int itemsPerPage, int offset, boolean lastPage) {#PageInfo-int-int-int-boolean-}
```
public PageInfo(int totalCount, int itemsPerPage, int offset, boolean lastPage)
```


初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| totalCount | int | 视图中项目的总计数 |
| itemsPerPage | int | 页面中的项目数量 |
| 偏移量 | int | 页面视图中的偏移量 |
| lastPage | boolean | 指示当前页面是否为视图中的最后一页 |

### PageInfo(int totalCount, int itemsPerPage, int offset, int absoluteOffset, boolean lastPage) {#PageInfo-int-int-int-int-boolean-}
```
public PageInfo(int totalCount, int itemsPerPage, int offset, int absoluteOffset, boolean lastPage)
```


初始化 [PageInfo](../../com.aspose.email/pageinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| totalCount | int | 视图中项目的总计数 |
| itemsPerPage | int |  |
| 偏移量 | int | 页面视图中的偏移量 |
| absoluteOffset | int |  |
| lastPage | boolean |  |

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
### getAbsoluteOffset() {#getAbsoluteOffset--}
```
public final int getAbsoluteOffset()
```


获取添加到页面起始索引的额外偏移量。

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getItemsPerPage() {#getItemsPerPage--}
```
public final int getItemsPerPage()
```


页面中的项目数量

**Returns:**
int
### getLastPage() {#getLastPage--}
```
public final boolean getLastPage()
```


指示当前页面是否是视图中的最后一页。

**Returns:**
boolean
### getNextPage() {#getNextPage--}
```
public PageInfo getNextPage()
```


下一页的信息，如果当前页面是最后一页则为 null

**Returns:**
[PageInfo](../../com.aspose.email/pageinfo)
### getPageOffset() {#getPageOffset--}
```
public final int getPageOffset()
```


获取页面的偏移量

**Returns:**
int
### getTotalCount() {#getTotalCount--}
```
public final int getTotalCount()
```


获取视图中项目的总数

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




### setAbsoluteOffset(int value) {#setAbsoluteOffset-int-}
```
public final void setAbsoluteOffset(int value)
```


获取添加到页面起始索引的额外偏移量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setItemsPerPage(int value) {#setItemsPerPage-int-}
```
public final void setItemsPerPage(int value)
```


页面中的项目数量

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setLastPage(boolean value) {#setLastPage-boolean-}
```
public final void setLastPage(boolean value)
```


指示当前页面是否是视图中的最后一页。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setPageOffset(int value) {#setPageOffset-int-}
```
public final void setPageOffset(int value)
```


获取页面的偏移量

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTotalCount(int value) {#setTotalCount-int-}
```
public final void setTotalCount(int value)
```


获取视图中项目的总数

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

