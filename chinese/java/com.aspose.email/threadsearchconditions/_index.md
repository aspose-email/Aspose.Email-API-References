---
title: "ThreadSearchConditions"
second_title: "Aspose.Email for Java API 参考"
description: "提供检索电子邮件线程的搜索条件。"
type: docs
weight: 709
url: /zh/java/com.aspose.email/threadsearchconditions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseSearchConditions](../../com.aspose.email/basesearchconditions)
```
public final class ThreadSearchConditions extends BaseSearchConditions
```

提供检索电子邮件线程的搜索条件。兼容在 https://tools.ietf.org/html/rfc5256 描述的 THREAD IMAP 扩展。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ThreadSearchConditions()](#ThreadSearchConditions--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlgorithm()](#getAlgorithm--) | 获取或设置 IMAP 服务器支持的线程算法。 |
| [getCharset()](#getCharset--) | 获取或设置字符集。 |
| [getClass()](#getClass--) |  |
| [getSince()](#getSince--) | 获取或设置搜索条件匹配的起始消息日期。 |
| [getText()](#getText--) | 获取或设置主题文本。 |
| [getUseUId()](#getUseUId--) | 获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlgorithm(String value)](#setAlgorithm-java.lang.String-) | 获取或设置 IMAP 服务器支持的线程算法。 |
| [setCharset(String value)](#setCharset-java.lang.String-) | 获取或设置字符集。 |
| [setSince(Date value)](#setSince-java.util.Date-) | 获取或设置搜索条件匹配的起始消息日期。 |
| [setText(String value)](#setText-java.lang.String-) | 获取或设置主题文本。 |
| [setUseUId(boolean value)](#setUseUId-boolean-) | 获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ThreadSearchConditions() {#ThreadSearchConditions--}
```
public ThreadSearchConditions()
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
### getAlgorithm() {#getAlgorithm--}
```
public final String getAlgorithm()
```


获取或设置 IMAP 服务器支持的线程算法。

**Returns:**
java.lang.String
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
### getSince() {#getSince--}
```
public final Date getSince()
```


获取或设置搜索条件匹配的起始消息日期。

**Returns:**
java.util.Date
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




### setAlgorithm(String value) {#setAlgorithm-java.lang.String-}
```
public final void setAlgorithm(String value)
```


获取或设置 IMAP 服务器支持的线程算法。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setCharset(String value) {#setCharset-java.lang.String-}
```
public final void setCharset(String value)
```


获取或设置字符集。指示出现在搜索条件中的字符串的字符集。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSince(Date value) {#setSince-java.util.Date-}
```
public final void setSince(Date value)
```


获取或设置搜索条件匹配的起始消息日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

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

