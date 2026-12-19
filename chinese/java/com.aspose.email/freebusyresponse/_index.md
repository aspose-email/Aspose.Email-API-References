---
title: "FreebusyResponse"
second_title: "Aspose.Email for Java API 参考"
description: "空闲/忙碌响应"
type: docs
weight: 271
url: /zh/java/com.aspose.email/freebusyresponse/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyResponse
```

空闲/忙碌响应
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FreebusyResponse()](#FreebusyResponse--) | 初始化 FreebusyResponse 类的新实例。 |
| [FreebusyResponse(Date timeMin, Date timeMax)](#FreebusyResponse-java.util.Date-java.util.Date-) | 初始化 FreebusyResponse 类的新实例。 |
| [FreebusyResponse(Date timeMin, Date timeMax, System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> groups, System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> calendars)](#FreebusyResponse-java.util.Date-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyGroupInfo--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyCalendarInfo--) | 初始化 FreebusyResponse 类的新实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [KIND](#KIND) | 资源 'calendar\#freeBusy' 的类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendars()](#getCalendars--) | 日历的空闲/忙碌信息列表。 |
| [getClass()](#getClass--) |  |
| [getGroups()](#getGroups--) | 组的展开。 |
| [getTimeMax()](#getTimeMax--) | 查询区间的结束时间。 |
| [getTimeMin()](#getTimeMin--) | 查询区间的开始时间。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setTimeMax(Date value)](#setTimeMax-java.util.Date-) | 查询区间的结束时间。 |
| [setTimeMin(Date value)](#setTimeMin-java.util.Date-) | 查询区间的开始时间。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyResponse() {#FreebusyResponse--}
```
public FreebusyResponse()
```


初始化 FreebusyResponse 类的新实例。

### FreebusyResponse(Date timeMin, Date timeMax) {#FreebusyResponse-java.util.Date-java.util.Date-}
```
public FreebusyResponse(Date timeMin, Date timeMax)
```


初始化 FreebusyResponse 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的开始时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |

### FreebusyResponse(Date timeMin, Date timeMax, System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> groups, System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> calendars) {#FreebusyResponse-java.util.Date-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyGroupInfo--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.FreebusyCalendarInfo--}
```
public FreebusyResponse(Date timeMin, Date timeMax, System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> groups, System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> calendars)
```


初始化 FreebusyResponse 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的开始时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| groups | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyGroupInfo> | 组的展开。 |
| calendars | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyCalendarInfo> | 日历的空闲/忙碌信息列表。 |

### KIND {#KIND}
```
public static final String KIND
```


资源 'calendar\#freeBusy' 的类型。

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
public final System.Collections.Generic.Dictionary<String,FreebusyCalendarInfo> getCalendars()
```


日历的空闲/忙碌信息列表。

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyCalendarInfo>
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGroups() {#getGroups--}
```
public final System.Collections.Generic.Dictionary<String,FreebusyGroupInfo> getGroups()
```


组的展开。

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.FreebusyGroupInfo>
### getTimeMax() {#getTimeMax--}
```
public final Date getTimeMax()
```


查询区间的结束时间。

**Returns:**
java.util.Date
### getTimeMin() {#getTimeMin--}
```
public final Date getTimeMin()
```


查询区间的开始时间。

**Returns:**
java.util.Date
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




### setTimeMax(Date value) {#setTimeMax-java.util.Date-}
```
public final void setTimeMax(Date value)
```


查询区间的结束时间。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setTimeMin(Date value) {#setTimeMin-java.util.Date-}
```
public final void setTimeMin(Date value)
```


查询区间的开始时间。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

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

