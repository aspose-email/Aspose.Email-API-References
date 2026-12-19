---
title: "SortConditions"
second_title: "Aspose.Email for Java API 参考"
description: "提供 SORT 扩展的搜索条件。"
type: docs
weight: 684
url: /zh/java/com.aspose.email/sortconditions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseSearchConditions](../../com.aspose.email/basesearchconditions)
```
public final class SortConditions extends BaseSearchConditions
```

提供 SORT 扩展的搜索条件。兼容在 https://tools.ietf.org/html/rfc5256 中描述的 SORT IMAP 扩展。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SortConditions()](#SortConditions--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCharset()](#getCharset--) | 获取或设置字符集。 |
| [getClass()](#getClass--) |  |
| [getReverseBy()](#getReverseBy--) | 获取或设置反向排序条件。后跟另一个排序条件时，产生该条件的效果，但以相反（降序）顺序。 |
| [getSince()](#getSince--) | 获取或设置搜索条件匹配的起始消息日期。 |
| [getSortBy()](#getSortBy--) | 获取或设置排序条件 |
| [getText()](#getText--) | 获取或设置主题文本。 |
| [getUseUId()](#getUseUId--) | 获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCharset(String value)](#setCharset-java.lang.String-) | 获取或设置字符集。 |
| [setReverseBy(int value)](#setReverseBy-int-) | 获取或设置反向排序条件。后跟另一个排序条件时，产生该条件的效果，但以相反（降序）顺序。 |
| [setSince(Date value)](#setSince-java.util.Date-) | 获取或设置搜索条件匹配的起始消息日期。 |
| [setSortBy(int value)](#setSortBy-int-) | 获取或设置排序条件 |
| [setText(String value)](#setText-java.lang.String-) | 获取或设置主题文本。 |
| [setUseUId(boolean value)](#setUseUId-boolean-) | 获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SortConditions() {#SortConditions--}
```
public SortConditions()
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
### getCharset() {#getCharset--}
```
public final String getCharset()
```


获取或设置字符集。指示出现在搜索条件中的字符串的字符集。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getReverseBy() {#getReverseBy--}
```
public final int getReverseBy()
```


获取或设置反向排序条件。后跟另一个排序条件时，产生该条件的效果，但以相反（降序）顺序。注意：REVERSE 只会反转单个条件，并且不会影响隐式的 "sequence number" 排序条件，即使所有其他条件相同。因此，REVERSE SUBJECT 的排序不同于对 SUBJECT 排序的反向顺序。可以通过使用额外的条件来避免，例如 SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。总体而言，最好（如果客户端具有 "reverse current ordering" 命令，则更快）在客户端反转结果，而不是发出新的 SORT。

**Returns:**
int
### getSince() {#getSince--}
```
public final Date getSince()
```


获取或设置搜索条件匹配的起始消息日期。

**Returns:**
java.util.Date
### getSortBy() {#getSortBy--}
```
public final int getSortBy()
```


获取或设置排序条件

**Returns:**
int
### getText() {#getText--}
```
public final String getText()
```


获取或设置主题文本。

**Returns:**
java.lang.String
### getUseUId() {#getUseUId--}
```
public final boolean getUseUId()
```


获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。

**Returns:**
boolean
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




### setCharset(String value) {#setCharset-java.lang.String-}
```
public final void setCharset(String value)
```


获取或设置字符集。指示出现在搜索条件中的字符串的字符集。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setReverseBy(int value) {#setReverseBy-int-}
```
public final void setReverseBy(int value)
```


获取或设置反向排序条件。后跟另一个排序条件时，产生该条件的效果，但以相反（降序）顺序。注意：REVERSE 只会反转单个条件，并且不会影响隐式的 "sequence number" 排序条件，即使所有其他条件相同。因此，REVERSE SUBJECT 的排序不同于对 SUBJECT 排序的反向顺序。可以通过使用额外的条件来避免，例如 SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。总体而言，最好（如果客户端具有 "reverse current ordering" 命令，则更快）在客户端反转结果，而不是发出新的 SORT。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSince(Date value) {#setSince-java.util.Date-}
```
public final void setSince(Date value)
```


获取或设置搜索条件匹配的起始消息日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setSortBy(int value) {#setSortBy-int-}
```
public final void setSortBy(int value)
```


获取或设置排序条件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


获取或设置主题文本。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseUId(boolean value) {#setUseUId-boolean-}
```
public final void setUseUId(boolean value)
```


获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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

