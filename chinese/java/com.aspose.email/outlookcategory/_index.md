---
title: "OutlookCategory"
second_title: "Aspose.Email for Java API 参考"
description: "表示用户可以用来对 Outlook 项目（如邮件和事件）进行分组的类别。"
type: docs
weight: 577
url: /zh/java/com.aspose.email/outlookcategory/
---

**Inheritance:**
java.lang.Object
```
public class OutlookCategory
```

表示用户可以用来对 Outlook 项目（如邮件和事件）进行分组的类别。用户在主列表中定义类别，并且可以将一个或多个这些用户定义的类别应用于项目。 https://docs.microsoft.com/en-us/graph/api/resources/outlookcategory?view=graph-rest-1.0
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [OutlookCategory()](#OutlookCategory--) | 初始化 [OutlookCategory](../../com.aspose.email/outlookcategory) 类的新实例。 |
| [OutlookCategory(String displayName, int preset)](#OutlookCategory-java.lang.String-int-) | 初始化 [OutlookCategory](../../com.aspose.email/outlookcategory) 类的新实例。 |
| [OutlookCategory(String itemId, String displayName, int preset)](#OutlookCategory-java.lang.String-java.lang.String-int-) | 初始化 [OutlookCategory](../../com.aspose.email/outlookcategory) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | 表示预设颜色常量的字符串，该常量用于描述类别，并映射到 25 种预定义颜色之一。 |
| [getDisplayName()](#getDisplayName--) | 唯一名称，用于标识用户邮箱中的类别。 |
| [getId()](#getId--) | 类别标识符 |
| [getPreset()](#getPreset--) | 预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setColor(String value)](#setColor-java.lang.String-) | 表示预设颜色常量的字符串，该常量用于描述类别，并映射到 25 种预定义颜色之一。 |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 唯一名称，用于标识用户邮箱中的类别。 |
| [setId(String value)](#setId-java.lang.String-) | 类别标识符 |
| [setPreset(int value)](#setPreset-int-) | 预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一。 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### OutlookCategory() {#OutlookCategory--}
```
public OutlookCategory()
```


初始化 [OutlookCategory](../../com.aspose.email/outlookcategory) 类的新实例。

### OutlookCategory(String displayName, int preset) {#OutlookCategory-java.lang.String-int-}
```
public OutlookCategory(String displayName, int preset)
```


初始化 [OutlookCategory](../../com.aspose.email/outlookcategory) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | java.lang.String | 唯一名称，用于标识用户邮箱中的类别。 |
| 预设 | int | 预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一 |

### OutlookCategory(String itemId, String displayName, int preset) {#OutlookCategory-java.lang.String-java.lang.String-int-}
```
public OutlookCategory(String itemId, String displayName, int preset)
```


初始化 [OutlookCategory](../../com.aspose.email/outlookcategory) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 项目 ID |
| displayName | java.lang.String | 唯一名称，用于标识用户邮箱中的类别。 |
| 预设 | int | 预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一 |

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
### getColor() {#getColor--}
```
public final String getColor()
```


表示预设颜色常量的字符串，该常量用于描述类别，并映射到 25 种预定义颜色之一。颜色的可能取值为预设常量，如 None、preset0 和 preset1。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。

**Returns:**
java.lang.String
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


唯一名称，用于标识用户邮箱中的类别。类别创建后，名称不可更改。

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


类别标识符

**Returns:**
java.lang.String
### getPreset() {#getPreset--}
```
public final int getPreset()
```


预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。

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




### setColor(String value) {#setColor-java.lang.String-}
```
public final void setColor(String value)
```


表示预设颜色常量的字符串，该常量用于描述类别，并映射到 25 种预定义颜色之一。颜色的可能取值为预设常量，如 None、preset0 和 preset1。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


唯一名称，用于标识用户邮箱中的类别。类别创建后，名称不可更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setId(String value) {#setId-java.lang.String-}
```
public final void setId(String value)
```


类别标识符

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreset(int value) {#setPreset-int-}
```
public final void setPreset(int value)
```


预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。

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

