---
title: "FreebusyGroupInfo"
second_title: "Aspose.Email for Java API 参考"
description: "指定属于组的日历列表。"
type: docs
weight: 269
url: /zh/java/com.aspose.email/freebusygroupinfo/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyGroupInfo
```

指定属于组的日历列表。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FreebusyGroupInfo()](#FreebusyGroupInfo--) | 初始化 FreebusyGroupInfo 类的新实例。 |
| [FreebusyGroupInfo(String groupId, ErrorDetails[] errors)](#FreebusyGroupInfo-java.lang.String-com.aspose.email.ErrorDetails---) | 初始化 FreebusyGroupInfo 类的新实例。 |
| [FreebusyGroupInfo(String groupId, String[] calendars)](#FreebusyGroupInfo-java.lang.String-java.lang.String---) | 初始化 FreebusyGroupInfo 类的新实例。 |
| [FreebusyGroupInfo(String groupId, Iterable<ErrorDetails> errors, Iterable<String> calendars)](#FreebusyGroupInfo-java.lang.String-java.lang.Iterable-com.aspose.email.ErrorDetails--java.lang.Iterable-java.lang.String--) | 初始化 FreebusyGroupInfo 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendars()](#getCalendars--) | 组内日历标识符的列表。 |
| [getClass()](#getClass--) |  |
| [getErrors()](#getErrors--) | 可选错误（如果组的计算失败）。 |
| [getGroupId()](#getGroupId--) | 组 ID |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setGroupId(String value)](#setGroupId-java.lang.String-) | 组 ID |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyGroupInfo() {#FreebusyGroupInfo--}
```
public FreebusyGroupInfo()
```


初始化 FreebusyGroupInfo 类的新实例。

### FreebusyGroupInfo(String groupId, ErrorDetails[] errors) {#FreebusyGroupInfo-java.lang.String-com.aspose.email.ErrorDetails---}
```
public FreebusyGroupInfo(String groupId, ErrorDetails[] errors)
```


初始化 FreebusyGroupInfo 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| groupId | java.lang.String | 组 ID |
| errors | [ErrorDetails\[\]](../../com.aspose.email/errordetails) | 可选错误（如果组的计算失败）。 |

### FreebusyGroupInfo(String groupId, String[] calendars) {#FreebusyGroupInfo-java.lang.String-java.lang.String---}
```
public FreebusyGroupInfo(String groupId, String[] calendars)
```


初始化 FreebusyGroupInfo 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| groupId | java.lang.String | 组 ID |
| calendars | java.lang.String[] | 组内日历标识符的列表。 |

### FreebusyGroupInfo(String groupId, Iterable<ErrorDetails> errors, Iterable<String> calendars) {#FreebusyGroupInfo-java.lang.String-java.lang.Iterable-com.aspose.email.ErrorDetails--java.lang.Iterable-java.lang.String--}
```
public FreebusyGroupInfo(String groupId, Iterable<ErrorDetails> errors, Iterable<String> calendars)
```


初始化 FreebusyGroupInfo 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| groupId | java.lang.String | 组 ID |
| 错误 | java.lang.Iterable<com.aspose.email.ErrorDetails> | 可选错误（如果组的计算失败）。 |
| calendars | java.lang.Iterable<java.lang.String> | 组内日历标识符的列表。 |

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
### getCalendars() {#getCalendars--}
```
public final List<String> getCalendars()
```


组内日历标识符的列表。

**Returns:**
java.util.List<java.lang.String>
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getErrors() {#getErrors--}
```
public final List<ErrorDetails> getErrors()
```


可选错误（如果组的计算失败）。

**Returns:**
java.util.List<com.aspose.email.ErrorDetails>
### getGroupId() {#getGroupId--}
```
public final String getGroupId()
```


组 ID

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




### setGroupId(String value) {#setGroupId-java.lang.String-}
```
public final void setGroupId(String value)
```


组 ID

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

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

