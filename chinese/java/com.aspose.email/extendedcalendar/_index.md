---
title: "ExtendedCalendar"
second_title: "Aspose.Email for Java API 参考"
description: "一组扩展元数据，例如单个日历的颜色。"
type: docs
weight: 238
url: /zh/java/com.aspose.email/extendedcalendar/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseDataObject](../../com.aspose.email/basedataobject), [com.aspose.email.Calendar](../../com.aspose.email/calendar)
```
public class ExtendedCalendar extends Calendar
```

单个日历的扩展元数据集合，例如颜色。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExtendedCalendar()](#ExtendedCalendar--) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar(String summary)](#ExtendedCalendar-java.lang.String-) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar(String id, String summary)](#ExtendedCalendar-java.lang.String-java.lang.String-) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar(String summary, String description, String location, String timeZone)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar(String id, String summary, String description, String location, String timeZone)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar(String id, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-) | 初始化 ExtendedCalendar 类的新实例。 |
| [ExtendedCalendar(String id, String eTag, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-) | 初始化 ExtendedCalendar 类的新实例。 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [CALENDAR_KIND](#CALENDAR-KIND) | 资源 'calendar\#calendar' 的类型。 |
| [EXTENDED_CALENDAR_KIND](#EXTENDED-CALENDAR-KIND) | 资源 'calendar\#calendarListEntry' 的类型。 |
| [LIST_KIND](#LIST-KIND) | 资源列表 'calendar\#calendarList' 的类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessRole()](#getAccessRole--) | 已认证用户在日历上拥有的有效访问角色。 |
| [getBackgroundColor()](#getBackgroundColor--) | 日历的主颜色，格式为 '\#0088aa'。 |
| [getClass()](#getClass--) |  |
| [getColorId()](#getColorId--) | 日历的颜色。 |
| [getConferenceProperties()](#getConferenceProperties--) | 获取此日历的会议属性。 |
| [getDefaultReminders()](#getDefaultReminders--) | 已认证用户对该日历的默认提醒。 |
| [getDescription()](#getDescription--) | 日历的描述。 |
| [getETag()](#getETag--) | ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。 |
| [getForegroundColor()](#getForegroundColor--) | 日历的前景颜色，格式为 '\#ffffff'。 |
| [getHidden()](#getHidden--) | 日历是否已从列表中隐藏。 |
| [getId()](#getId--) | 资源的标识符。 |
| [getKind()](#getKind--) | 资源的类型 |
| [getLocation()](#getLocation--) | 日历的地理位置（自由文本）。 |
| [getNotificationSettings()](#getNotificationSettings--) | 已认证用户收到的该日历的通知。 |
| [getPrimary()](#getPrimary--) | 日历是否为已认证用户的主日历。 |
| [getSelected()](#getSelected--) | 日历内容是否显示在日历 UI 中。 |
| [getSummary()](#getSummary--) | 日历的标题。 |
| [getSummaryOverride()](#getSummaryOverride--) | 已认证用户为此日历设置的摘要。 |
| [getTimeZone()](#getTimeZone--) | 日历的时区。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBackgroundColor(String value)](#setBackgroundColor-java.lang.String-) | 日历的主颜色，格式为 '\#0088aa'。 |
| [setColorId(String value)](#setColorId-java.lang.String-) | 日历的颜色。 |
| [setDefaultReminders(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)](#setDefaultReminders-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----) | 已认证用户对该日历的默认提醒。 |
| [setDescription(String value)](#setDescription-java.lang.String-) | 日历的描述。 |
| [setETag(String value)](#setETag-java.lang.String-) | ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。 |
| [setForegroundColor(String value)](#setForegroundColor-java.lang.String-) | 日历的前景颜色，格式为 '\#ffffff'。 |
| [setHidden(boolean value)](#setHidden-boolean-) | 日历是否已从列表中隐藏。 |
| [setId(String value)](#setId-java.lang.String-) | 资源的标识符。 |
| [setLocation(String value)](#setLocation-java.lang.String-) | 日历的地理位置（自由文本）。 |
| [setNotificationSettings(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)](#setNotificationSettings-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----) | 已认证用户收到的该日历的通知。 |
| [setPrimary(boolean value)](#setPrimary-boolean-) | 日历是否为已认证用户的主日历。 |
| [setSelected(boolean value)](#setSelected-boolean-) | 日历内容是否显示在日历 UI 中。 |
| [setSummary(String value)](#setSummary-java.lang.String-) | 日历的标题。 |
| [setSummaryOverride(String value)](#setSummaryOverride-java.lang.String-) | 已认证用户为此日历设置的摘要。 |
| [setTimeZone(String value)](#setTimeZone-java.lang.String-) | 日历的时区。 |
| [toString()](#toString--) | 返回表示对象实例的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExtendedCalendar() {#ExtendedCalendar--}
```
public ExtendedCalendar()
```


初始化 ExtendedCalendar 类的新实例。

### ExtendedCalendar(String summary) {#ExtendedCalendar-java.lang.String-}
```
public ExtendedCalendar(String summary)
```


初始化 ExtendedCalendar 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| summary | java.lang.String | 日历的标题。 |

### ExtendedCalendar(String id, String summary) {#ExtendedCalendar-java.lang.String-java.lang.String-}
```
public ExtendedCalendar(String id, String summary)
```


初始化 ExtendedCalendar 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 资源的标识符。 |
| summary | java.lang.String | 日历的标题。 |

### ExtendedCalendar(String summary, String description, String location, String timeZone) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public ExtendedCalendar(String summary, String description, String location, String timeZone)
```


初始化 ExtendedCalendar 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| summary | java.lang.String | 日历的标题。 |
| 描述 | java.lang.String | 日历的描述。 |
| location | java.lang.String | 日历的地理位置（自由文本）。 |
| timeZone | java.lang.String | 日历的时区。 |

### ExtendedCalendar(String id, String summary, String description, String location, String timeZone) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public ExtendedCalendar(String id, String summary, String description, String location, String timeZone)
```


初始化 ExtendedCalendar 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 资源的标识符。 |
| summary | java.lang.String | 日历的标题。 |
| 描述 | java.lang.String | 日历的描述。 |
| location | java.lang.String | 日历的地理位置（自由文本）。 |
| timeZone | java.lang.String | 日历的时区。 |

### ExtendedCalendar(String id, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-}
```
public ExtendedCalendar(String id, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)
```


初始化 ExtendedCalendar 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 资源的标识符。 |
| summary | java.lang.String | 日历的标题。 |
| 描述 | java.lang.String | 日历的描述。 |
| location | java.lang.String | 日历的地理位置（自由文本）。 |
| timeZone | java.lang.String | 日历的时区。 |
| summaryOverride | java.lang.String | 已认证用户为此日历设置的摘要。 |
| colorId | java.lang.String | 日历的颜色。这是指向颜色定义中 'calendar' 部分条目的 ID（参见 'colors' 端点）。 |
| backgroundColor | java.lang.String | 日历的主颜色，格式为 '\\#0088aa'。此属性取代基于索引的 colorId 属性。 |
| foregroundColor | java.lang.String | 日历的前景颜色，格式为 '\\#ffffff'。此属性取代基于索引的 colorId 属性。 |
| hidden | boolean | 日历是否已从列表中隐藏。默认值为 False。 |
| selected | boolean | 日历内容是否显示在日历 UI 中。默认值为 False。 |
| accessRole | int | 已认证用户在日历上拥有的有效访问角色。只读。可能的值有： |
| defaultReminders | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] | 已认证用户对该日历的默认提醒。 |
| primary | boolean | 日历是否为已认证用户的主日历。只读。默认值为 False。 |

### ExtendedCalendar(String id, String eTag, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-}
```
public ExtendedCalendar(String id, String eTag, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)
```


初始化 ExtendedCalendar 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 资源的标识符。 |
| eTag | java.lang.String | 实体标签 |
| summary | java.lang.String | 日历的标题。 |
| 描述 | java.lang.String | 日历的描述。 |
| location | java.lang.String | 日历的地理位置（自由文本）。 |
| timeZone | java.lang.String | 日历的时区。 |
| summaryOverride | java.lang.String | 已认证用户为此日历设置的摘要。 |
| colorId | java.lang.String | 日历的颜色。这是指向颜色定义中 'calendar' 部分条目的 ID（参见 'colors' 端点）。 |
| backgroundColor | java.lang.String | 日历的主颜色，格式为 '\\#0088aa'。此属性取代基于索引的 colorId 属性。 |
| foregroundColor | java.lang.String | 日历的前景颜色，格式为 '\\#ffffff'。此属性取代基于索引的 colorId 属性。 |
| hidden | boolean | 日历是否已从列表中隐藏。默认值为 False。 |
| selected | boolean | 日历内容是否显示在日历 UI 中。默认值为 False。 |
| accessRole | int | 已认证用户在日历上拥有的有效访问角色。只读。可能的值有： |
| defaultReminders | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] | 已认证用户对该日历的默认提醒。 |
| primary | boolean | 日历是否为已认证用户的主日历。只读。默认值为 False。 |

### CALENDAR_KIND {#CALENDAR-KIND}
```
public static final String CALENDAR_KIND
```


资源 'calendar\#calendar' 的类型。

### EXTENDED_CALENDAR_KIND {#EXTENDED-CALENDAR-KIND}
```
public static final String EXTENDED_CALENDAR_KIND
```


资源 'calendar\#calendarListEntry' 的类型。

### LIST_KIND {#LIST-KIND}
```
public static final String LIST_KIND
```


资源列表 'calendar\#calendarList' 的类型。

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
### getAccessRole() {#getAccessRole--}
```
public int getAccessRole()
```


已认证用户在日历上拥有的有效访问角色。只读。可能的值有：

**Returns:**
int
### getBackgroundColor() {#getBackgroundColor--}
```
public String getBackgroundColor()
```


日历的主颜色，格式为 '\\#0088aa'。此属性取代基于索引的 colorId 属性。

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColorId() {#getColorId--}
```
public String getColorId()
```


日历的颜色。这是指向颜色定义中 'calendar' 部分条目的 ID（参见 'colors' 端点）。

**Returns:**
java.lang.String
### getConferenceProperties() {#getConferenceProperties--}
```
public ConferenceProperties getConferenceProperties()
```


获取此日历的会议属性。

**Returns:**
[ConferenceProperties](../../com.aspose.email/conferenceproperties)
### getDefaultReminders() {#getDefaultReminders--}
```
public System.Collections.Generic.KeyValuePair<Integer,Integer>[] getDefaultReminders()
```


已认证用户对该日历的默认提醒。

**Returns:**
com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[]
### getDescription() {#getDescription--}
```
public String getDescription()
```


日历的描述。

**Returns:**
java.lang.String
### getETag() {#getETag--}
```
public String getETag()
```


ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。这使缓存更加高效，并节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止资源的同步更新相互覆盖。

**Returns:**
java.lang.String
### getForegroundColor() {#getForegroundColor--}
```
public String getForegroundColor()
```


日历的前景颜色，格式为 '\\#ffffff'。此属性取代基于索引的 colorId 属性。

**Returns:**
java.lang.String
### getHidden() {#getHidden--}
```
public boolean getHidden()
```


日历是否已从列表中隐藏。默认值为 False。

**Returns:**
boolean
### getId() {#getId--}
```
public String getId()
```


资源的标识符。

**Returns:**
java.lang.String
### getKind() {#getKind--}
```
public String getKind()
```


资源的类型

**Returns:**
java.lang.String
### getLocation() {#getLocation--}
```
public String getLocation()
```


日历的地理位置（自由文本）。

**Returns:**
java.lang.String
### getNotificationSettings() {#getNotificationSettings--}
```
public System.Collections.Generic.KeyValuePair<Integer,Integer>[] getNotificationSettings()
```


已认证用户收到的该日历的通知。

**Returns:**
com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[]
### getPrimary() {#getPrimary--}
```
public boolean getPrimary()
```


日历是否为已认证用户的主日历。只读。默认值为 False。

**Returns:**
boolean
### getSelected() {#getSelected--}
```
public boolean getSelected()
```


日历内容是否显示在日历 UI 中。默认值为 False。

**Returns:**
boolean
### getSummary() {#getSummary--}
```
public String getSummary()
```


日历的标题。

**Returns:**
java.lang.String
### getSummaryOverride() {#getSummaryOverride--}
```
public String getSummaryOverride()
```


已认证用户为此日历设置的摘要。

**Returns:**
java.lang.String
### getTimeZone() {#getTimeZone--}
```
public String getTimeZone()
```


日历的时区。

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




### setBackgroundColor(String value) {#setBackgroundColor-java.lang.String-}
```
public void setBackgroundColor(String value)
```


日历的主颜色，格式为 '\\#0088aa'。此属性取代基于索引的 colorId 属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setColorId(String value) {#setColorId-java.lang.String-}
```
public void setColorId(String value)
```


日历的颜色。这是指向颜色定义中 'calendar' 部分条目的 ID（参见 'colors' 端点）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setDefaultReminders(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value) {#setDefaultReminders-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----}
```
public void setDefaultReminders(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)
```


已认证用户对该日历的默认提醒。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] |  |

### setDescription(String value) {#setDescription-java.lang.String-}
```
public void setDescription(String value)
```


日历的描述。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setETag(String value) {#setETag-java.lang.String-}
```
public void setETag(String value)
```


ETag（实体标签）是 HTTP 提供的多种用于网页缓存验证的机制之一，可让客户端发出条件请求。这使缓存更加高效，并节省带宽，因为如果内容未改变，Web 服务器无需发送完整响应。ETag 还可用于乐观并发控制，以帮助防止资源的同步更新相互覆盖。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setForegroundColor(String value) {#setForegroundColor-java.lang.String-}
```
public void setForegroundColor(String value)
```


日历的前景颜色，格式为 '\\#ffffff'。此属性取代基于索引的 colorId 属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setHidden(boolean value) {#setHidden-boolean-}
```
public void setHidden(boolean value)
```


日历是否已从列表中隐藏。默认值为 False。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setId(String value) {#setId-java.lang.String-}
```
public void setId(String value)
```


资源的标识符。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setLocation(String value) {#setLocation-java.lang.String-}
```
public void setLocation(String value)
```


日历的地理位置（自由文本）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setNotificationSettings(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value) {#setNotificationSettings-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----}
```
public void setNotificationSettings(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)
```


已认证用户收到的该日历的通知。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] |  |

### setPrimary(boolean value) {#setPrimary-boolean-}
```
public void setPrimary(boolean value)
```


日历是否为已认证用户的主日历。只读。默认值为 False。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setSelected(boolean value) {#setSelected-boolean-}
```
public void setSelected(boolean value)
```


日历内容是否显示在日历 UI 中。默认值为 False。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setSummary(String value) {#setSummary-java.lang.String-}
```
public void setSummary(String value)
```


日历的标题。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSummaryOverride(String value) {#setSummaryOverride-java.lang.String-}
```
public void setSummaryOverride(String value)
```


已认证用户为此日历设置的摘要。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeZone(String value) {#setTimeZone-java.lang.String-}
```
public void setTimeZone(String value)
```


日历的时区。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```


返回表示对象实例的字符串。

**Returns:**
java.lang.String - 返回表示对象实例的字符串。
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

