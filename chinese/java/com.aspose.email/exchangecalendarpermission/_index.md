---
title: "ExchangeCalendarPermission"
second_title: "Aspose.Email for Java API 参考"
description: "表示日历文件夹上的权限。"
type: docs
weight: 194
url: /zh/java/com.aspose.email/exchangecalendarpermission/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ExchangeBasePermission](../../com.aspose.email/exchangebasepermission)
```
public final class ExchangeCalendarPermission extends ExchangeBasePermission
```

表示日历文件夹上的权限。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeCalendarPermission(ExchangeFolderUserInfo userInfo)](#ExchangeCalendarPermission-com.aspose.email.ExchangeFolderUserInfo-) | 初始化 [ExchangeFolderPermission](../../com.aspose.email/exchangefolderpermission) 类的新实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [canCreateItems()](#canCreateItems--) | 获取或设置一个值，指示客户端是否可以在文件夹中创建项。 |
| [canCreateItems(boolean value)](#canCreateItems-boolean-) | 获取或设置一个值，指示客户端是否可以在文件夹中创建项。 |
| [canCreateSubFolders()](#canCreateSubFolders--) | 获取或设置一个值，指示客户端是否可以创建子文件夹。 |
| [canCreateSubFolders(boolean value)](#canCreateSubFolders-boolean-) | 获取或设置一个值，指示客户端是否可以创建子文件夹。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeleteItems()](#getDeleteItems--) | 获取或设置一个值，指示客户端是否可以删除项。 |
| [getEditItems()](#getEditItems--) | 获取或设置一个值，指示客户端是否可以编辑项。 |
| [getPermissionLevel()](#getPermissionLevel--) | 获取或设置用户在文件夹上拥有的权限组合。 |
| [getReadItems()](#getReadItems--) | 获取或设置一个值，指示用户是否有权限读取文件夹中的项目。 |
| [getUserInfo()](#getUserInfo--) | 获取或设置拥有文件夹访问权限的用户或委托用户 |
| [hashCode()](#hashCode--) |  |
| [isFolderContact()](#isFolderContact--) | 获取或设置一个值，指示用户是否是文件夹的联系人。 |
| [isFolderOwner()](#isFolderOwner--) | 获取或设置一个值，指示用户是否是文件夹的所有者。 |
| [isFolderVisible()](#isFolderVisible--) | 获取或设置一个值，指示用户是否可以查看文件夹。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDeleteItems(int value)](#setDeleteItems-int-) | 获取或设置一个值，指示客户端是否可以删除项。 |
| [setEditItems(int value)](#setEditItems-int-) | 获取或设置一个值，指示客户端是否可以编辑项。 |
| [setFolderContact(boolean value)](#setFolderContact-boolean-) | 获取或设置一个值，指示用户是否是文件夹的联系人。 |
| [setFolderOwner(boolean value)](#setFolderOwner-boolean-) | 获取或设置一个值，指示用户是否是文件夹的所有者。 |
| [setFolderVisible(boolean value)](#setFolderVisible-boolean-) | 获取或设置一个值，指示用户是否可以查看文件夹。 |
| [setPermissionLevel(int value)](#setPermissionLevel-int-) | 获取或设置用户在文件夹上拥有的权限组合。 |
| [setReadItems(int value)](#setReadItems-int-) | 获取或设置一个值，指示用户是否有权限读取文件夹中的项目。 |
| [setUserInfo(ExchangeFolderUserInfo value)](#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-) | 获取或设置拥有文件夹访问权限的用户或委托用户 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeCalendarPermission(ExchangeFolderUserInfo userInfo) {#ExchangeCalendarPermission-com.aspose.email.ExchangeFolderUserInfo-}
```
public ExchangeCalendarPermission(ExchangeFolderUserInfo userInfo)
```


初始化 [ExchangeFolderPermission](../../com.aspose.email/exchangefolderpermission) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userInfo | [ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo) | 指定拥有文件夹访问权限的用户或委托用户 |

### canCreateItems() {#canCreateItems--}
```
public final boolean canCreateItems()
```


获取或设置一个值，指示客户端是否可以在文件夹中创建项。

**Returns:**
boolean
### canCreateItems(boolean value) {#canCreateItems-boolean-}
```
public final void canCreateItems(boolean value)
```


获取或设置一个值，指示客户端是否可以在文件夹中创建项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### canCreateSubFolders() {#canCreateSubFolders--}
```
public final boolean canCreateSubFolders()
```


获取或设置一个值，指示客户端是否可以创建子文件夹。

**Returns:**
boolean
### canCreateSubFolders(boolean value) {#canCreateSubFolders-boolean-}
```
public final void canCreateSubFolders(boolean value)
```


获取或设置一个值，指示客户端是否可以创建子文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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
### getDeleteItems() {#getDeleteItems--}
```
public final int getDeleteItems()
```


获取或设置一个值，指示客户端是否可以删除项。

**Returns:**
int
### getEditItems() {#getEditItems--}
```
public final int getEditItems()
```


获取或设置一个值，指示客户端是否可以编辑项。

**Returns:**
int
### getPermissionLevel() {#getPermissionLevel--}
```
public final int getPermissionLevel()
```


获取或设置用户在文件夹上拥有的权限组合。

**Returns:**
int
### getReadItems() {#getReadItems--}
```
public final int getReadItems()
```


获取或设置一个值，指示用户是否有权限读取文件夹中的项目。

**Returns:**
int
### getUserInfo() {#getUserInfo--}
```
public final ExchangeFolderUserInfo getUserInfo()
```


获取或设置拥有文件夹访问权限的用户或委托用户

**Returns:**
[ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFolderContact() {#isFolderContact--}
```
public final boolean isFolderContact()
```


获取或设置一个值，指示用户是否是文件夹的联系人。

**Returns:**
boolean
### isFolderOwner() {#isFolderOwner--}
```
public final boolean isFolderOwner()
```


获取或设置一个值，指示用户是否是文件夹的所有者。

**Returns:**
boolean
### isFolderVisible() {#isFolderVisible--}
```
public final boolean isFolderVisible()
```


获取或设置一个值，指示用户是否可以查看文件夹。

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setDeleteItems(int value) {#setDeleteItems-int-}
```
public final void setDeleteItems(int value)
```


获取或设置一个值，指示客户端是否可以删除项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setEditItems(int value) {#setEditItems-int-}
```
public final void setEditItems(int value)
```


获取或设置一个值，指示客户端是否可以编辑项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setFolderContact(boolean value) {#setFolderContact-boolean-}
```
public final void setFolderContact(boolean value)
```


获取或设置一个值，指示用户是否是文件夹的联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setFolderOwner(boolean value) {#setFolderOwner-boolean-}
```
public final void setFolderOwner(boolean value)
```


获取或设置一个值，指示用户是否是文件夹的所有者。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setFolderVisible(boolean value) {#setFolderVisible-boolean-}
```
public final void setFolderVisible(boolean value)
```


获取或设置一个值，指示用户是否可以查看文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setPermissionLevel(int value) {#setPermissionLevel-int-}
```
public final void setPermissionLevel(int value)
```


获取或设置用户在文件夹上拥有的权限组合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setReadItems(int value) {#setReadItems-int-}
```
public final void setReadItems(int value)
```


获取或设置一个值，指示用户是否有权限读取文件夹中的项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUserInfo(ExchangeFolderUserInfo value) {#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-}
```
public final void setUserInfo(ExchangeFolderUserInfo value)
```


获取或设置拥有文件夹访问权限的用户或委托用户

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo) |  |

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

