---
title: "CalendarReader"
second_title: "Aspose.Email for Java API 参考"
description: "允许从文件或流中读取包含多个事件的日历到 Appointment 对象。"
type: docs
weight: 97
url: /zh/java/com.aspose.email/calendarreader/
---

**Inheritance:**
java.lang.Object
```
public class CalendarReader
```

允许从文件或流中读取包含多个事件的日历到 Appointment 对象。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [CalendarReader(String path)](#CalendarReader-java.lang.String-) | 使用源文件和默认的 Appointment LoadOptions 初始化 CalendarReader 的新实例。 |
| [CalendarReader(String path, AppointmentLoadOptions options)](#CalendarReader-java.lang.String-com.aspose.email.AppointmentLoadOptions-) | 使用源文件和 Appointment LoadOptions 初始化 CalendarReader 的新实例。 |
| [CalendarReader(InputStream stream)](#CalendarReader-java.io.InputStream-) | 使用源流和默认的 Appointment LoadOptions 初始化 CalendarReader 的新实例。 |
| [CalendarReader(InputStream stream, AppointmentLoadOptions options)](#CalendarReader-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-) | 使用源流和 Appointment LoadOptions 初始化 CalendarReader 的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | 获取 Vevent 组件的数量。 |
| [getCurrent()](#getCurrent--) | 当前读取的事件。 |
| [getMethod()](#getMethod--) | 获取与 iCalendar 对象关联的日历对象方法类型。 |
| [getVersion()](#getVersion--) | 获取日历的版本。 |
| [hashCode()](#hashCode--) |  |
| [isMultiEvents()](#isMultiEvents--) | 获取日历是否包含多个事件。 |
| [loadAsMultiple()](#loadAsMultiple--) | 从包含多个事件的日历加载事件列表。 |
| [nextEvent()](#nextEvent--) | 从源读取下一个 Event 并将其保存到 Current。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CalendarReader(String path) {#CalendarReader-java.lang.String-}
```
public CalendarReader(String path)
```


使用源文件和默认的 Appointment LoadOptions 初始化 CalendarReader 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | java.lang.String | 源文件的路径。 |

### CalendarReader(String path, AppointmentLoadOptions options) {#CalendarReader-java.lang.String-com.aspose.email.AppointmentLoadOptions-}
```
public CalendarReader(String path, AppointmentLoadOptions options)
```


使用源文件和 Appointment LoadOptions 初始化 CalendarReader 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 路径 | java.lang.String | 源文件的路径。 |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | 附加 LoadOptions。 |

### CalendarReader(InputStream stream) {#CalendarReader-java.io.InputStream-}
```
public CalendarReader(InputStream stream)
```


使用源流和默认的 Appointment LoadOptions 初始化 CalendarReader 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 源流。 |

### CalendarReader(InputStream stream, AppointmentLoadOptions options) {#CalendarReader-java.io.InputStream-com.aspose.email.AppointmentLoadOptions-}
```
public CalendarReader(InputStream stream, AppointmentLoadOptions options)
```


使用源流和 Appointment LoadOptions 初始化 CalendarReader 的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.InputStream | 源流。 |
| options | [AppointmentLoadOptions](../../com.aspose.email/appointmentloadoptions) | 附加 LoadOptions。 |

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
### getCount() {#getCount--}
```
public final int getCount()
```


获取 Vevent 组件的数量。

**Returns:**
int
### getCurrent() {#getCurrent--}
```
public final Appointment getCurrent()
```


当前读取的事件。

**Returns:**
[Appointment](../../com.aspose.email/appointment)
### getMethod() {#getMethod--}
```
public final int getMethod()
```


获取与 iCalendar 对象关联的日历对象方法类型。

**Returns:**
int
### getVersion() {#getVersion--}
```
public final String getVersion()
```


获取日历的版本。

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isMultiEvents() {#isMultiEvents--}
```
public final boolean isMultiEvents()
```


获取日历是否包含多个事件。

**Returns:**
boolean
### loadAsMultiple() {#loadAsMultiple--}
```
public final List<Appointment> loadAsMultiple()
```


从包含多个事件的日历加载事件列表。

**Returns:**
java.util.List<com.aspose.email.Appointment> -
### nextEvent() {#nextEvent--}
```
public final boolean nextEvent()
```


从源读取下一个 Event 并将其保存到 Current。

**Returns:**
boolean - 成功返回 true，否则返回 false。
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

