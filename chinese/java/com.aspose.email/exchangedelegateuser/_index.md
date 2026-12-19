---
title: "ExchangeDelegateUser"
second_title: "Aspose.Email for Java API 参考"
description: "表示被授予对主邮箱访问权限的用户"
type: docs
weight: 204
url: /zh/java/com.aspose.email/exchangedelegateuser/
---

**Inheritance:**
java.lang.Object
```
public final class ExchangeDelegateUser
```

表示被授予对主邮箱访问权限的用户
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeDelegateUser()](#ExchangeDelegateUser--) | 初始化一个新的 [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) 类的实例 |
| [ExchangeDelegateUser(String primarySmtpAddress, int permissionLevel)](#ExchangeDelegateUser-java.lang.String-int-) | 初始化一个新的 [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) 类的实例，针对指定用户并在所有文件夹上设置指定的权限级别 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFolderPermissions()](#getFolderPermissions--) | 获取或设置委托用户的文件夹权限 |
| [getOptions()](#getOptions--) | 获取或设置其他选项 |
| [getUserInfo()](#getUserInfo--) | 获取或设置用户信息 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFolderPermissions(ExchangeDelegatePermissions value)](#setFolderPermissions-com.aspose.email.ExchangeDelegatePermissions-) | 获取或设置委托用户的文件夹权限 |
| [setOptions(int value)](#setOptions-int-) | 获取或设置其他选项 |
| [setUserInfo(ExchangeFolderUserInfo value)](#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-) | 获取或设置用户信息 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeDelegateUser() {#ExchangeDelegateUser--}
```
public ExchangeDelegateUser()
```


初始化一个新的 [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) 类的实例

### ExchangeDelegateUser(String primarySmtpAddress, int permissionLevel) {#ExchangeDelegateUser-java.lang.String-int-}
```
public ExchangeDelegateUser(String primarySmtpAddress, int permissionLevel)
```


初始化一个新的 [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) 类的实例，针对指定用户并在所有文件夹上设置指定的权限级别

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| primarySmtpAddress | java.lang.String | 用户的主 SMTP 地址 |
| permissionLevel | int | 授予用户在所有文件夹上的权限级别 |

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
### getFolderPermissions() {#getFolderPermissions--}
```
public final ExchangeDelegatePermissions getFolderPermissions()
```


获取或设置委托用户的文件夹权限

**Returns:**
[ExchangeDelegatePermissions](../../com.aspose.email/exchangedelegatepermissions)
### getOptions() {#getOptions--}
```
public final int getOptions()
```


获取或设置其他选项

**Returns:**
int
### getUserInfo() {#getUserInfo--}
```
public final ExchangeFolderUserInfo getUserInfo()
```


获取或设置用户信息

**Returns:**
[ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo)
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




### setFolderPermissions(ExchangeDelegatePermissions value) {#setFolderPermissions-com.aspose.email.ExchangeDelegatePermissions-}
```
public final void setFolderPermissions(ExchangeDelegatePermissions value)
```


获取或设置委托用户的文件夹权限

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ExchangeDelegatePermissions](../../com.aspose.email/exchangedelegatepermissions) |  |

### setOptions(int value) {#setOptions-int-}
```
public final void setOptions(int value)
```


获取或设置其他选项

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setUserInfo(ExchangeFolderUserInfo value) {#setUserInfo-com.aspose.email.ExchangeFolderUserInfo-}
```
public final void setUserInfo(ExchangeFolderUserInfo value)
```


获取或设置用户信息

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

