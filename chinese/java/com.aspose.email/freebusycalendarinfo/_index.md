---
title: "FreebusyCalendarInfo"
second_title: "Aspose.Email for Java API 参考"
description: "定义指定日历的空闲/忙碌信息列表。"
type: docs
weight: 268
url: /zh/java/com.aspose.email/freebusycalendarinfo/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyCalendarInfo
```

定义指定日历的空闲/忙碌信息列表。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FreebusyCalendarInfo()](#FreebusyCalendarInfo--) | 初始化 FreebusyCalendarInfo 类的新实例。 |
| [FreebusyCalendarInfo(String calendarId, ErrorDetails[] errors)](#FreebusyCalendarInfo-java.lang.String-com.aspose.email.ErrorDetails---) | 初始化 FreebusyCalendarInfo 类的新实例。 |
| [FreebusyCalendarInfo(String calendarId, Range[] busy)](#FreebusyCalendarInfo-java.lang.String-com.aspose.email.Range---) | 初始化 FreebusyCalendarInfo 类的新实例。 |
| [FreebusyCalendarInfo(String calendarId, Iterable<ErrorDetails> errors, Iterable<Range> busy)](#FreebusyCalendarInfo-java.lang.String-java.lang.Iterable-com.aspose.email.ErrorDetails--java.lang.Iterable-com.aspose.email.Range--) | 初始化 FreebusyCalendarInfo 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBusy()](#getBusy--) | 此日历应视为忙碌的时间范围列表。 |
| [getCalendarId()](#getCalendarId--) | 日历标识 |
| [getClass()](#getClass--) |  |
| [getErrors()](#getErrors--) | 可选错误（如果日历计算失败）。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarId(String value)](#setCalendarId-java.lang.String-) | 日历标识 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyCalendarInfo() {#FreebusyCalendarInfo--}
```
public FreebusyCalendarInfo()
```


初始化 FreebusyCalendarInfo 类的新实例。

### FreebusyCalendarInfo(String calendarId, ErrorDetails[] errors) {#FreebusyCalendarInfo-java.lang.String-com.aspose.email.ErrorDetails---}
```
public FreebusyCalendarInfo(String calendarId, ErrorDetails[] errors)
```


初始化 FreebusyCalendarInfo 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识 |
| errors | [ErrorDetails\[\]](../../com.aspose.email/errordetails) | 可选错误（如果日历计算失败）。 |

### FreebusyCalendarInfo(String calendarId, Range[] busy) {#FreebusyCalendarInfo-java.lang.String-com.aspose.email.Range---}
```
public FreebusyCalendarInfo(String calendarId, Range[] busy)
```


初始化 FreebusyCalendarInfo 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识 |
| busy | [Range\[\]](../../com.aspose.email/range) | 此日历应视为忙碌的时间范围列表。 |

### FreebusyCalendarInfo(String calendarId, Iterable<ErrorDetails> errors, Iterable<Range> busy) {#FreebusyCalendarInfo-java.lang.String-java.lang.Iterable-com.aspose.email.ErrorDetails--java.lang.Iterable-com.aspose.email.Range--}
```
public FreebusyCalendarInfo(String calendarId, Iterable<ErrorDetails> errors, Iterable<Range> busy)
```


初始化 FreebusyCalendarInfo 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarId | java.lang.String | 日历标识 |
| 错误 | java.lang.Iterable<com.aspose.email.ErrorDetails> | 可选错误（如果日历计算失败）。 |
| 忙碌 | java.lang.Iterable<com.aspose.email.Range> | 此日历应视为忙碌的时间范围列表。 |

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
### getBusy() {#getBusy--}
```
public final List<Range> getBusy()
```


此日历应视为忙碌的时间范围列表。

**Returns:**
java.util.List<com.aspose.email.Range>
### getCalendarId() {#getCalendarId--}
```
public final String getCalendarId()
```


日历标识

**Returns:**
java.lang.String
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


可选错误（如果日历计算失败）。

**Returns:**
java.util.List<com.aspose.email.ErrorDetails>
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




### setCalendarId(String value) {#setCalendarId-java.lang.String-}
```
public final void setCalendarId(String value)
```


日历标识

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

