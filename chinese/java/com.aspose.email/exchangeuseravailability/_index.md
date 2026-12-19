---
title: "ExchangeUserAvailability"
second_title: "Aspose.Email for Java API 参考"
description: "表示用户可用性信息"
type: docs
weight: 232
url: /zh/java/com.aspose.email/exchangeuseravailability/
---

**Inheritance:**
java.lang.Object
```
public final class ExchangeUserAvailability
```

表示用户可用性信息
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeUserAvailability()](#ExchangeUserAvailability--) | 初始化一个新的 [ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability) 类实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendarAppointments()](#getCalendarAppointments--) | 获取用户日历中的日程安排。 |
| [getClass()](#getClass--) |  |
| [getUser()](#getUser--) | 获取用户的 SMTP 地址。 |
| [getWorkingHours()](#getWorkingHours--) | 获取工作时间。 |
| [getWorkingHours(Date date)](#getWorkingHours-java.util.Date-) | 获取指定日期的工作时间，考虑用户的时区。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeUserAvailability() {#ExchangeUserAvailability--}
```
public ExchangeUserAvailability()
```


初始化一个新的 [ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability) 类实例。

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
### getCalendarAppointments() {#getCalendarAppointments--}
```
public final ExchangeCalendarEventCollection getCalendarAppointments()
```


获取用户日历中的日程安排。

**Returns:**
[ExchangeCalendarEventCollection](../../com.aspose.email/exchangecalendareventcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getUser() {#getUser--}
```
public final String getUser()
```


获取用户的 SMTP 地址。

**Returns:**
java.lang.String
### getWorkingHours() {#getWorkingHours--}
```
public final ExchangeUserWorkingHoursCollection getWorkingHours()
```


获取工作时间。

**Returns:**
[ExchangeUserWorkingHoursCollection](../../com.aspose.email/exchangeuserworkinghourscollection)
### getWorkingHours(Date date) {#getWorkingHours-java.util.Date-}
```
public final DateRange getWorkingHours(Date date)
```


获取指定日期的工作时间，考虑用户的时区。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 日期 | java.util.Date | 获取信息的日期。 |

**Returns:**
[DateRange](../../com.aspose.email/daterange) - A start and end time of the working day for the specified date.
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

