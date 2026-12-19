---
title: "AppointmentQueryBuilder"
second_title: "Aspose.Email for Java API 参考"
description: "表示由 Exchange 协议使用的搜索表达式构建器。"
type: docs
weight: 44
url: /zh/java/com.aspose.email/appointmentquerybuilder/
---

**Inheritance:**
java.lang.Object
```
public final class AppointmentQueryBuilder
```

表示由 Exchange 协议使用的搜索表达式构建器。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEnd()](#getEnd--) | 获取允许使用指定 End 字段查找项目的字段。 |
| [getEndTimeZoneId()](#getEndTimeZoneId--) | 获取允许使用指定 EndTimeZoneId 查找项目的字段。 |
| [getLocation()](#getLocation--) | 获取允许使用指定 Location 查找项目的字段。 |
| [getOriginalStart()](#getOriginalStart--) | 获取允许使用指定 OriginalStart 字段查找项目的字段。 |
| [getStart()](#getStart--) | 获取允许使用指定 Start 字段查找项目的字段。 |
| [getStartTimeZoneId()](#getStartTimeZoneId--) | 获取允许使用指定 StartTimeZoneId 查找项目的字段。 |
| [hashCode()](#hashCode--) |  |
| [isAllDayEvent()](#isAllDayEvent--) | 获取允许查找 AllDayEvent 项目的字段。 |
| [isCancelled()](#isCancelled--) | 获取允许查找已取消项目的字段。 |
| [isMeeting()](#isMeeting--) | 获取允许查找 Meeting 项目的字段。 |
| [isOrganizer()](#isOrganizer--) | 获取允许查找用户为组织者的项目的字段。 |
| [isRecurring()](#isRecurring--) | 获取允许查找循环项目的字段。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCalendarView(Date startDate, Date endDate, int maxEntriesReturned)](#setCalendarView-java.util.Date-java.util.Date-int-) | 如果指定了 CalendarView，服务将在 StartDate 和 EndDate 指定的范围内返回单个日历项目以及循环日历项目的出现列表。 |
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
### getEnd() {#getEnd--}
```
public final DateComparisonField getEnd()
```


获取允许使用指定 End 字段查找项目的字段。

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getEndTimeZoneId() {#getEndTimeZoneId--}
```
public final StringComparisonField getEndTimeZoneId()
```


获取允许使用指定 EndTimeZoneId 查找项目的字段。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getLocation() {#getLocation--}
```
public final StringComparisonField getLocation()
```


获取允许使用指定 Location 查找项目的字段。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getOriginalStart() {#getOriginalStart--}
```
public final DateComparisonField getOriginalStart()
```


获取允许使用指定 OriginalStart 字段查找项目的字段。

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getStart() {#getStart--}
```
public final DateComparisonField getStart()
```


获取允许使用指定 Start 字段查找项目的字段。

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getStartTimeZoneId() {#getStartTimeZoneId--}
```
public final StringComparisonField getStartTimeZoneId()
```


获取允许使用指定 StartTimeZoneId 查找项目的字段。

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isAllDayEvent() {#isAllDayEvent--}
```
public final BoolComparisonField isAllDayEvent()
```


获取允许查找 AllDayEvent 项目的字段。

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isCancelled() {#isCancelled--}
```
public final BoolComparisonField isCancelled()
```


获取允许查找已取消项目的字段。

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isMeeting() {#isMeeting--}
```
public final BoolComparisonField isMeeting()
```


获取允许查找 Meeting 项目的字段。

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isOrganizer() {#isOrganizer--}
```
public final BoolComparisonField isOrganizer()
```


获取允许查找用户为组织者的项目的字段。

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### isRecurring() {#isRecurring--}
```
public final BoolComparisonField isRecurring()
```


获取允许查找循环项目的字段。

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCalendarView(Date startDate, Date endDate, int maxEntriesReturned) {#setCalendarView-java.util.Date-java.util.Date-int-}
```
public final void setCalendarView(Date startDate, Date endDate, int maxEntriesReturned)
```


如果指定了 CalendarView，服务将在 StartDate 和 EndDate 指定的范围内返回单个日历项目以及循环日历项目的出现列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startDate | java.util.Date | 标识查询日历项目的时间跨度的开始。 |
| endDate | java.util.Date | 标识查询日历项目的时间跨度的结束。 |
| maxEntriesReturned | int | 描述结果的最大数量。（值 <= 0 表示所有结果） |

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

