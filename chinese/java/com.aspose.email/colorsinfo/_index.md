---
title: "ColorsInfo"
second_title: "Aspose.Email for Java API 参考"
description: "包含日历和事件的颜色定义"
type: docs
weight: 109
url: /zh/java/com.aspose.email/colorsinfo/
---

**Inheritance:**
java.lang.Object
```
public class ColorsInfo
```

包含日历和事件的颜色定义
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ColorsInfo()](#ColorsInfo--) | 初始化一个新的 ColorsInfo 类实例。 |
| [ColorsInfo(Date updated, System.Collections.Generic.Dictionary<String,Colors> calendar, System.Collections.Generic.Dictionary<String,Colors> evnt)](#ColorsInfo-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--) | 初始化一个新的 ColorsInfo 类实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [KIND](#KIND) | 资源 'calendar\#colors' 的类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCalendar()](#getCalendar--) | 日历颜色调色板，将颜色 ID 映射到其定义。 |
| [getClass()](#getClass--) |  |
| [getEvent()](#getEvent--) | 事件颜色调色板，将颜色 ID 映射到其定义。 |
| [getUpdated()](#getUpdated--) | 颜色调色板的最后修改时间。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setUpdated(Date value)](#setUpdated-java.util.Date-) | 颜色调色板的最后修改时间。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ColorsInfo() {#ColorsInfo--}
```
public ColorsInfo()
```


初始化一个新的 ColorsInfo 类实例。

### ColorsInfo(Date updated, System.Collections.Generic.Dictionary<String,Colors> calendar, System.Collections.Generic.Dictionary<String,Colors> evnt) {#ColorsInfo-java.util.Date-com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--com.aspose.ms.System.Collections.Generic.Dictionary-java.lang.String-com.aspose.email.Colors--}
```
public ColorsInfo(Date updated, System.Collections.Generic.Dictionary<String,Colors> calendar, System.Collections.Generic.Dictionary<String,Colors> evnt)
```


初始化一个新的 ColorsInfo 类实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 已更新 | java.util.Date | 颜色调色板的最后修改时间。 |
| 日历 | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors> | 日历颜色调色板，将颜色 ID 映射到其定义。 |
| evnt | com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors> | 事件颜色调色板，将颜色 ID 映射到其定义。 |

### KIND {#KIND}
```
public static final String KIND
```


资源 'calendar\#colors' 的类型。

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
### getCalendar() {#getCalendar--}
```
public final System.Collections.Generic.Dictionary<String,Colors> getCalendar()
```


日历颜色调色板，将颜色 ID 映射到其定义。'calendarListEntry' 资源在其 'color' 字段中引用这些颜色 ID 之一。

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors>
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getEvent() {#getEvent--}
```
public final System.Collections.Generic.Dictionary<String,Colors> getEvent()
```


事件颜色调色板，将颜色 ID 映射到其定义。'event' 资源可能在其 'color' 字段中引用这些颜色 ID 之一。

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,com.aspose.email.Colors>
### getUpdated() {#getUpdated--}
```
public final Date getUpdated()
```


颜色调色板的最后修改时间。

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




### setUpdated(Date value) {#setUpdated-java.util.Date-}
```
public final void setUpdated(Date value)
```


颜色调色板的最后修改时间。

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

