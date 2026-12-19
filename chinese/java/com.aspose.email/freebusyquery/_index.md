---
title: "FreebusyQuery"
second_title: "Aspose.Email for Java API 参考"
description: "请求一组日历的空闲/忙碌信息。"
type: docs
weight: 270
url: /zh/java/com.aspose.email/freebusyquery/
---

**Inheritance:**
java.lang.Object
```
public class FreebusyQuery
```

请求一组日历的空闲/忙碌信息。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FreebusyQuery()](#FreebusyQuery--) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery(Date timeMin, Date timeMax, Iterable<String> items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.Iterable-java.lang.String--) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Iterable<String> items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Iterable-java.lang.String--) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, Iterable<String> items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.Iterable-java.lang.String--) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery(Date timeMin, Date timeMax, String[] items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String...-) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, String[] items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.String...-) | 初始化 FreebusyQuery 类的新实例。 |
| [FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, String[] items)](#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.String...-) | 初始化 FreebusyQuery 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarExpansionMax()](#getCalendarExpansionMax--) | 提供 FreeBusy 信息的日历的最大数量。 |
| [getClass()](#getClass--) |  |
| [getGroupExpansionMax()](#getGroupExpansionMax--) | 单个组可提供的日历标识符的最大数量。 |
| [getItems()](#getItems--) | 要查询的日历和/或组的列表。 |
| [getTimeMax()](#getTimeMax--) | 查询区间的结束时间。 |
| [getTimeMin()](#getTimeMin--) | 查询区间的开始时间。 |
| [getTimeZone()](#getTimeZone--) | 响应中使用的时区。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarExpansionMax(Integer value)](#setCalendarExpansionMax-java.lang.Integer-) | 提供 FreeBusy 信息的日历的最大数量。 |
| [setGroupExpansionMax(Integer value)](#setGroupExpansionMax-java.lang.Integer-) | 单个组可提供的日历标识符的最大数量。 |
| [setTimeMax(Date value)](#setTimeMax-java.util.Date-) | 查询区间的结束时间。 |
| [setTimeMin(Date value)](#setTimeMin-java.util.Date-) | 查询区间的开始时间。 |
| [setTimeZone(String value)](#setTimeZone-java.lang.String-) | 响应中使用的时区。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FreebusyQuery() {#FreebusyQuery--}
```
public FreebusyQuery()
```


初始化 FreebusyQuery 类的新实例。

### FreebusyQuery(Date timeMin, Date timeMax, Iterable<String> items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.Iterable-java.lang.String--}
```
public FreebusyQuery(Date timeMin, Date timeMax, Iterable<String> items)
```


初始化 FreebusyQuery 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的结束时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| items | java.lang.Iterable<java.lang.String> | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Iterable<String> items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Iterable-java.lang.String--}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Iterable<String> items)
```


初始化 FreebusyQuery 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的结束时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| timeZone | java.lang.String | 响应中使用的时区。可选。默认是 UTC。 |
| items | java.lang.Iterable<java.lang.String> | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, Iterable<String> items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.Iterable-java.lang.String--}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, Iterable<String> items)
```


初始化 FreebusyQuery 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的结束时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| timeZone | java.lang.String | 响应中使用的时区。可选。默认是 UTC。 |
| groupExpansionMax | java.lang.Integer | 单个组可提供的日历标识符的最大数量。可选。如果组的成员超过此值，将返回错误。 |
| calendarExpansionMax | java.lang.Integer | 提供 FreeBusy 信息的日历的最大数量。可选。 |
| items | java.lang.Iterable<java.lang.String> | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

### FreebusyQuery(Date timeMin, Date timeMax, String[] items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String...-}
```
public FreebusyQuery(Date timeMin, Date timeMax, String[] items)
```


初始化 FreebusyQuery 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的结束时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| items | java.lang.String[] | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, String[] items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.String...-}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, String[] items)
```


初始化 FreebusyQuery 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的结束时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| timeZone | java.lang.String | 响应中使用的时区。可选。默认是 UTC。 |
| items | java.lang.String[] | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

### FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, String[] items) {#FreebusyQuery-java.util.Date-java.util.Date-java.lang.String-java.lang.Integer-java.lang.Integer-java.lang.String...-}
```
public FreebusyQuery(Date timeMin, Date timeMax, String timeZone, Integer groupExpansionMax, Integer calendarExpansionMax, String[] items)
```


初始化 FreebusyQuery 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeMin | java.util.Date | 查询区间的结束时间。 |
| timeMax | java.util.Date | 查询区间的结束时间。 |
| timeZone | java.lang.String | 响应中使用的时区。可选。默认是 UTC。 |
| groupExpansionMax | java.lang.Integer | 单个组可提供的日历标识符的最大数量。可选。如果组的成员超过此值，将返回错误。 |
| calendarExpansionMax | java.lang.Integer | 提供 FreeBusy 信息的日历的最大数量。可选。 |
| items | java.lang.String[] | 要查询的日历和/或组的列表。包含日历或组的标识符。 |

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
### getCalendarExpansionMax() {#getCalendarExpansionMax--}
```
public final Integer getCalendarExpansionMax()
```


提供 FreeBusy 信息的日历的最大数量。可选。

**Returns:**
java.lang.Integer
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGroupExpansionMax() {#getGroupExpansionMax--}
```
public final Integer getGroupExpansionMax()
```


单个组可提供的日历标识符的最大数量。可选。如果组的成员超过此值，将返回错误。

**Returns:**
java.lang.Integer
### getItems() {#getItems--}
```
public final List<String> getItems()
```


要查询的日历和/或组的列表。包含日历或组的标识符。

**Returns:**
java.util.List<java.lang.String>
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
### getTimeZone() {#getTimeZone--}
```
public final String getTimeZone()
```


响应中使用的时区。可选。默认是 UTC。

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




### setCalendarExpansionMax(Integer value) {#setCalendarExpansionMax-java.lang.Integer-}
```
public final void setCalendarExpansionMax(Integer value)
```


提供 FreeBusy 信息的日历的最大数量。可选。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.Integer |  |

### setGroupExpansionMax(Integer value) {#setGroupExpansionMax-java.lang.Integer-}
```
public final void setGroupExpansionMax(Integer value)
```


单个组可提供的日历标识符的最大数量。可选。如果组的成员超过此值，将返回错误。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.Integer |  |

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

### setTimeZone(String value) {#setTimeZone-java.lang.String-}
```
public final void setTimeZone(String value)
```


响应中使用的时区。可选。默认是 UTC。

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

