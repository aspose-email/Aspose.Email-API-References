---
title: "GraphFolderInfo"
second_title: "Aspose.Email for Java API 参考"
description: "表示关于个人文件夹的信息。"
type: docs
weight: 287
url: /zh/java/com.aspose.email/graphfolderinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseRestObject](../../com.aspose.email/baserestobject)
```
public class GraphFolderInfo extends BaseRestObject
```

表示关于个人文件夹的信息。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [GraphFolderInfo(MapiPropertyCollection properties)](#GraphFolderInfo-com.aspose.email.MapiPropertyCollection-) | 初始化 [FolderInfo](../../com.aspose.email/folderinfo) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getContainerClass()](#getContainerClass--) | 获取文件夹对象的容器类。 |
| [getContentCount()](#getContentCount--) | 获取文件夹中项目的总数。 |
| [getContentUnreadCount()](#getContentUnreadCount--) | 获取文件夹中未读项目的数量。 |
| [getDisplayName()](#getDisplayName--) | 获取文件夹的显示名称。 |
| [getItemId()](#getItemId--) | 获取条目 ID 的字符串表示形式。 |
| [getProperties()](#getProperties--) | 获取 MAPI 属性。 |
| [hasSubFolders()](#hasSubFolders--) | 获取一个值，指示 Folder 对象是否具有任何子文件夹。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 获取文件夹的显示名称。 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphFolderInfo(MapiPropertyCollection properties) {#GraphFolderInfo-com.aspose.email.MapiPropertyCollection-}
```
public GraphFolderInfo(MapiPropertyCollection properties)
```


初始化 [FolderInfo](../../com.aspose.email/folderinfo) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| properties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | 此文件夹的 MapiProperties |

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
### getContainerClass() {#getContainerClass--}
```
public String getContainerClass()
```


获取文件夹对象的容器类。

值：容器类。

**Returns:**
java.lang.String
### getContentCount() {#getContentCount--}
```
public int getContentCount()
```


获取文件夹中项目的总数。

值：内容计数。

**Returns:**
int
### getContentUnreadCount() {#getContentUnreadCount--}
```
public int getContentUnreadCount()
```


获取文件夹中未读项目的数量。

值：未读内容计数。

**Returns:**
int
### getDisplayName() {#getDisplayName--}
```
public String getDisplayName()
```


获取文件夹的显示名称。

值：显示名称。

**Returns:**
java.lang.String
### getItemId() {#getItemId--}
```
public String getItemId()
```


获取条目 ID 的字符串表示形式。

值：条目 ID 字符串。

**Returns:**
java.lang.String
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取 MAPI 属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### hasSubFolders() {#hasSubFolders--}
```
public boolean hasSubFolders()
```


获取一个值，指示 Folder 对象是否具有任何子文件夹。

值：是否有子文件夹。

**Returns:**
boolean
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




### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public void setDisplayName(String value)
```


获取文件夹的显示名称。

值：显示名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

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

