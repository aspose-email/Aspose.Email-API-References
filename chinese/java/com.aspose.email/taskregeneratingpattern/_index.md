---
title: "TaskRegeneratingPattern"
second_title: "Aspose.Email for Java API 参考"
description: "表示再生重复模式，指定在当前任务完成后经过多少天、周、月或年，下一个出现的时间。"
type: docs
weight: 702
url: /zh/java/com.aspose.email/taskregeneratingpattern/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.RecurrencePattern](../../com.aspose.email/recurrencepattern)
```
public final class TaskRegeneratingPattern extends RecurrencePattern
```

表示再生循环模式，指定在当前任务完成后多少天、周、月或年后应出现下一次任务。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [TaskRegeneratingPattern(int type, int interval)](#TaskRegeneratingPattern-int-int-) | 初始化一个新的 [TaskRegeneratingPattern](../../com.aspose.email/taskregeneratingpattern) 类的实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEndDate()](#getEndDate--) | 获取或设置结束日期。 |
| [getInterval()](#getInterval--) | 获取或设置重复单位的数量。 |
| [getOccurs()](#getOccurs--) | 获取或设置重复模式的出现次数。 |
| [getRegeneratingType()](#getRegeneratingType--) | 获取或设置再生模式的类型。 |
| [getWeekStart()](#getWeekStart--) | 获取或设置一周的起始日。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndDate(Date value)](#setEndDate-java.util.Date-) | 获取或设置结束日期。 |
| [setInterval(int value)](#setInterval-int-) | 获取或设置重复单位的数量。 |
| [setOccurs(int value)](#setOccurs-int-) | 获取或设置重复模式的出现次数。 |
| [setRegeneratingType(int value)](#setRegeneratingType-int-) | 获取或设置再生模式的类型。 |
| [setWeekStart(int value)](#setWeekStart-int-) | 获取或设置一周的起始日。 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [to_RecurrencePattern(String value)](#to-RecurrencePattern-java.lang.String-) | 将 ICalendar 格式的重复模式字符串表示转换为对象 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TaskRegeneratingPattern(int type, int interval) {#TaskRegeneratingPattern-int-int-}
```
public TaskRegeneratingPattern(int type, int interval)
```


初始化一个新的 [TaskRegeneratingPattern](../../com.aspose.email/taskregeneratingpattern) 类的实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| type | int | 指定再生模式的类型。 |
| interval | int | 指定在当前任务完成后经过多少天、周、月或年，下一个出现的时间。 |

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
### getRegeneratingType() {#getRegeneratingType--}
```
public final int getRegeneratingType()
```


获取或设置再生模式的类型。

**Returns:**
int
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

### setRegeneratingType(int value) {#setRegeneratingType-int-}
```
public final void setRegeneratingType(int value)
```


获取或设置再生模式的类型。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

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

