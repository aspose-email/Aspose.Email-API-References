---
title: "GraphNotebook"
second_title: "Aspose.Email for Java API 参考"
description: "... 一个 OneNote 笔记本。"
type: docs
weight: 295
url: /zh/java/com.aspose.email/graphnotebook/
---

**Inheritance:**
java.lang.Object
```
public class GraphNotebook
```

[...][] A OneNote notebook.


[...]: https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [GraphNotebook()](#GraphNotebook--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fromJsonArray(JSONObject jsonValue, int resource, String resourceId)](#fromJsonArray-com.aspose.json.JSONObject-int-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getCreatedBy()](#getCreatedBy--) | 创建该项目的用户、设备和应用程序的标识。 |
| [getCreatedDateTime()](#getCreatedDateTime--) | 笔记本创建的日期和时间。 |
| [getDisplayName()](#getDisplayName--) | 笔记本的名称。 |
| [getId()](#getId--) | 笔记本的唯一标识符。 |
| [getLastModifiedBy()](#getLastModifiedBy--) | 创建该项目的用户、设备和应用程序的标识。 |
| [getLastModifiedDateTime()](#getLastModifiedDateTime--) | 笔记本最近一次修改的日期和时间。 |
| [getLinks()](#getLinks--) | 打开笔记本的链接。 |
| [getSectionGroupsUrl()](#getSectionGroupsUrl--) | sectionGroups 导航属性的 URL，返回笔记本中的所有节组。 |
| [getSectionsUrl()](#getSectionsUrl--) | sections 导航属性的 URL，返回笔记本中的所有节。 |
| [getSelf()](#getSelf--) | 可获取笔记本详细信息的端点。 |
| [getUserRole()](#getUserRole--) | 可能的取值有：Owner、Contributor、Reader、None。 |
| [hashCode()](#hashCode--) |  |
| [isDefault()](#isDefault--) | 指示此笔记本是否为用户的默认笔记本。 |
| [isShared()](#isShared--) | 指示笔记本是否已共享。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 笔记本的名称。 |
| [setLinks(GraphNotebookLinks value)](#setLinks-com.aspose.email.GraphNotebookLinks-) | 打开笔记本的链接。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphNotebook() {#GraphNotebook--}
```
public GraphNotebook()
```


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
### fromJsonArray(JSONObject jsonValue, int resource, String resourceId) {#fromJsonArray-com.aspose.json.JSONObject-int-java.lang.String-}
```
public static GraphNotebookCollection fromJsonArray(JSONObject jsonValue, int resource, String resourceId)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| jsonValue | com.aspose.json.JSONObject |  |
| resource | int |  |
| resourceId | java.lang.String |  |

**Returns:**
[GraphNotebookCollection](../../com.aspose.email/graphnotebookcollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCreatedBy() {#getCreatedBy--}
```
public final GraphIdentitySet getCreatedBy()
```


创建该项目的用户、设备和应用程序的标识。只读。

**Returns:**
[GraphIdentitySet](../../com.aspose.email/graphidentityset)
### getCreatedDateTime() {#getCreatedDateTime--}
```
public final System.DateTimeOffset getCreatedDateTime()
```


笔记本创建的日期和时间。时间戳使用 ISO 8601 格式表示日期和时间信息，始终为 UTC 时间。例如，2014 年 1 月 1 日午夜 UTC 表示为：'2014-01-01T00:00:00Z'。只读。

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


笔记本的名称。

**Returns:**
java.lang.String
### getId() {#getId--}
```
public final String getId()
```


笔记本的唯一标识符。只读。

**Returns:**
java.lang.String
### getLastModifiedBy() {#getLastModifiedBy--}
```
public final GraphIdentitySet getLastModifiedBy()
```


创建该项目的用户、设备和应用程序的标识。只读。

**Returns:**
[GraphIdentitySet](../../com.aspose.email/graphidentityset)
### getLastModifiedDateTime() {#getLastModifiedDateTime--}
```
public final System.DateTimeOffset getLastModifiedDateTime()
```


笔记本最近一次修改的日期和时间。时间戳使用 ISO 8601 格式表示日期和时间信息，始终为 UTC 时间。例如，2014 年 1 月 1 日午夜 UTC 表示为：'2014-01-01T00:00:00Z'。只读。

**Returns:**
com.aspose.ms.System.DateTimeOffset
### getLinks() {#getLinks--}
```
public final GraphNotebookLinks getLinks()
```


打开笔记本的链接。如果已安装，oneNoteClientURL 链接将在 OneNote 本机客户端中打开笔记本。oneNoteWebURL 链接将在网页上的 OneNote 中打开笔记本。

**Returns:**
[GraphNotebookLinks](../../com.aspose.email/graphnotebooklinks)
### getSectionGroupsUrl() {#getSectionGroupsUrl--}
```
public final String getSectionGroupsUrl()
```


sectionGroups 导航属性的 URL，返回笔记本中的所有节组。只读。

**Returns:**
java.lang.String
### getSectionsUrl() {#getSectionsUrl--}
```
public final String getSectionsUrl()
```


sections 导航属性的 URL，返回笔记本中的所有节。只读。

**Returns:**
java.lang.String
### getSelf() {#getSelf--}
```
public final String getSelf()
```


可获取笔记本详细信息的端点。只读。

**Returns:**
java.lang.String
### getUserRole() {#getUserRole--}
```
public final int getUserRole()
```


可能的值有：Owner、Contributor、Reader、None。Owner 表示对笔记本的所有者级别访问。Contributor 表示对笔记本的读/写访问。Reader 表示对笔记本的只读访问。只读。

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefault() {#isDefault--}
```
public final Boolean isDefault()
```


指示此是否为用户的默认笔记本。只读。

**Returns:**
java.lang.Boolean
### isShared() {#isShared--}
```
public final Boolean isShared()
```


指示笔记本是否已共享。如果为 true，则笔记本的内容可以被所有者之外的其他人看到。只读。

**Returns:**
java.lang.Boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


笔记本的名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setLinks(GraphNotebookLinks value) {#setLinks-com.aspose.email.GraphNotebookLinks-}
```
public final void setLinks(GraphNotebookLinks value)
```


打开笔记本的链接。如果已安装，oneNoteClientURL 链接将在 OneNote 本机客户端中打开笔记本。oneNoteWebURL 链接将在网页上的 OneNote 中打开笔记本。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [GraphNotebookLinks](../../com.aspose.email/graphnotebooklinks) |  |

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

