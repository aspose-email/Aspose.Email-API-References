---
title: "WeeklyRecurrencePattern"
second_title: "Aspose.Email for Java API 参考"
description: "表示每周重复类型的重复模式。"
type: docs
weight: 765
url: /zh/java/com.aspose.email/weeklyrecurrencepattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.RecurrencePattern](../../com.aspose.email/recurrencepattern)
```
public class WeeklyRecurrencePattern extends RecurrencePattern
```

表示每周重复类型的重复模式。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [WeeklyRecurrencePattern(Date endDate)](#WeeklyRecurrencePattern-java.util.Date-) | 初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。 |
| [WeeklyRecurrencePattern(int occurs)](#WeeklyRecurrencePattern-int-) | 初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。 |
| [WeeklyRecurrencePattern(Date endDate, int interval)](#WeeklyRecurrencePattern-java.util.Date-int-) | 初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。 |
| [WeeklyRecurrencePattern(int occurs, int interval)](#WeeklyRecurrencePattern-int-int-) | 初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | 获取或设置结束日期。 |
| [getInterval()](#getInterval--) | 获取或设置重复单位的数量。 |
| [getOccurs()](#getOccurs--) | 获取或设置重复模式的出现次数。 |
| [getStartDays()](#getStartDays--) | 获取或设置开始天数。 |
| [getWeekStart()](#getWeekStart--) | 获取或设置一周的起始日。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | 获取或设置结束日期。 |
| [setInterval(int value)](#setInterval-int-) | 获取或设置重复单位的数量。 |
| [setOccurs(int value)](#setOccurs-int-) | 获取或设置重复模式的出现次数。 |
| [setStartDays(int[] value)](#setStartDays-int---) | 获取或设置开始天数。 |
| [setWeekStart(int value)](#setWeekStart-int-) | 获取或设置一周的起始日。 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [to_RecurrencePattern(String value)](#to-RecurrencePattern-java.lang.String-) | 将 ICalendar 格式的重复模式字符串表示转换为对象 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### WeeklyRecurrencePattern(Date endDate) {#WeeklyRecurrencePattern-java.util.Date-}
```
public WeeklyRecurrencePattern(Date endDate)
```


初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| endDate | java.util.Date | 结束日期。 |

### WeeklyRecurrencePattern(int occurs) {#WeeklyRecurrencePattern-int-}
```
public WeeklyRecurrencePattern(int occurs)
```


初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发生 | int | 出现的次数。 |

### WeeklyRecurrencePattern(Date endDate, int interval) {#WeeklyRecurrencePattern-java.util.Date-int-}
```
public WeeklyRecurrencePattern(Date endDate, int interval)
```


初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| endDate | java.util.Date | 结束日期。 |
| interval | int | 循环单位的数量。 |

### WeeklyRecurrencePattern(int occurs, int interval) {#WeeklyRecurrencePattern-int-int-}
```
public WeeklyRecurrencePattern(int occurs, int interval)
```


初始化 [WeeklyRecurrencePattern](../../com.aspose.email/weeklyrecurrencepattern) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发生 | int | 出现的次数。 |
| interval | int | 循环单位的数量。 |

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
### getEndDate() {#getEndDate--}
```
public final Date getEndDate()
```


获取或设置结束日期。

值：结束日期。

**Returns:**
java.util.Date
### getInterval() {#getInterval--}
```
public final int getInterval()
```


获取或设置重复单位的数量。

值：重复单位的数量。

**Returns:**
int
### getOccurs() {#getOccurs--}
```
public final int getOccurs()
```


获取或设置重复模式的出现次数。

值：出现次数。

**Returns:**
int
### getStartDays() {#getStartDays--}
```
public final int[] getStartDays()
```


获取或设置开始天数。

值：开始天数。

**Returns:**
int[]
### getWeekStart() {#getWeekStart--}
```
public final int getWeekStart()
```


获取或设置一周的起始日。

值：周的起始日。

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




### setEndDate(Date value) {#setEndDate-java.util.Date-}
```
public final void setEndDate(Date value)
```


获取或设置结束日期。

值：结束日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setInterval(int value) {#setInterval-int-}
```
public final void setInterval(int value)
```


获取或设置重复单位的数量。

值：重复单位的数量。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setOccurs(int value) {#setOccurs-int-}
```
public final void setOccurs(int value)
```


获取或设置重复模式的出现次数。

值：出现次数。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setStartDays(int[] value) {#setStartDays-int---}
```
public final void setStartDays(int[] value)
```


获取或设置开始天数。

值：开始天数。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int[] |  |

### setWeekStart(int value) {#setWeekStart-int-}
```
public final void setWeekStart(int value)
```


获取或设置一周的起始日。

值：周的起始日。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```


返回表示当前对象的字符串。

**Returns:**
java.lang.String - 表示当前对象的字符串。
### to_RecurrencePattern(String value) {#to-RecurrencePattern-java.lang.String-}
```
public static RecurrencePattern to_RecurrencePattern(String value)
```


将 ICalendar 格式的重复模式字符串表示转换为对象

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String | 返回 RecurrencePattern 对象 |

**Returns:**
[RecurrencePattern](../../com.aspose.email/recurrencepattern)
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

