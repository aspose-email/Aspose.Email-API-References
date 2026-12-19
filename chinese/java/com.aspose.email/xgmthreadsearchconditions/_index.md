---
title: "XGMThreadSearchConditions"
second_title: "Aspose.Email for Java API 参考"
description: "提供检索电子邮件线程的搜索条件。"
type: docs
weight: 766
url: /zh/java/com.aspose.email/xgmthreadsearchconditions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseSearchConditions](../../com.aspose.email/basesearchconditions)
```
public final class XGMThreadSearchConditions extends BaseSearchConditions
```

提供检索电子邮件线程的搜索条件。兼容在 https://developers.google.com/gmail/imap/imap-extensions\#checking\_for\_the\_presence\_of\_extensions 中描述的 X-GM-EXT-1 IMAP 扩展。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [XGMThreadSearchConditions()](#XGMThreadSearchConditions--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCharset()](#getCharset--) | 获取或设置字符集。 |
| [getClass()](#getClass--) |  |
| [getConversationId()](#getConversationId--) | 获取或设置 Gmail 提供的用于关联邮件组的 conversation id。 |
| [getSince()](#getSince--) | 获取或设置搜索条件匹配的起始消息日期。 |
| [getText()](#getText--) | 获取或设置主题文本。 |
| [getUseUId()](#getUseUId--) | 获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCharset(String value)](#setCharset-java.lang.String-) | 获取或设置字符集。 |
| [setConversationId(String value)](#setConversationId-java.lang.String-) | 获取或设置 Gmail 提供的用于关联邮件组的 conversation id。 |
| [setSince(Date value)](#setSince-java.util.Date-) | 获取或设置搜索条件匹配的起始消息日期。 |
| [setText(String value)](#setText-java.lang.String-) | 获取或设置主题文本。 |
| [setUseUId(boolean value)](#setUseUId-boolean-) | 获取或设置一个值，指示搜索方法是返回消息的序列号还是 UID。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### XGMThreadSearchConditions() {#XGMThreadSearchConditions--}
```
public XGMThreadSearchConditions()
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
### getConversationId() {#getConversationId--}
```
public final String getConversationId()
```


获取或设置 Gmail 提供的用于关联邮件组的 conversation id。

**Returns:**
java.lang.String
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




### setCharset(String value) {#setCharset-java.lang.String-}
```
public final void setCharset(String value)
```


获取或设置字符集。指示出现在搜索条件中的字符串的字符集。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setConversationId(String value) {#setConversationId-java.lang.String-}
```
public final void setConversationId(String value)
```


获取或设置 Gmail 提供的用于关联邮件组的 conversation id。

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

