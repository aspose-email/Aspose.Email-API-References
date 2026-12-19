---
title: "ImapRestoreSettingsAsync"
second_title: "Aspose.Email for Java API 参考"
description: "ImapClient.Restore 异步方法的设置。"
type: docs
weight: 347
url: /zh/java/com.aspose.email/imaprestoresettingsasync/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ImapRestoreSettings](../../com.aspose.email/imaprestoresettings)
```
public class ImapRestoreSettingsAsync extends ImapRestoreSettings
```

ImapClient.Restore 异步方法的设置。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ImapRestoreSettingsAsync()](#ImapRestoreSettingsAsync--) | 初始化 RestoreSettingsAsync 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBeforeItemCallback()](#getBeforeItemCallback--) | 当处理下一个项目（消息或文件夹）时调用的回调。 |
| [getCallback()](#getCallback--) | 引用在相应的异步操作完成时要调用的方法。 |
| [getClass()](#getClass--) |  |
| [getConnection()](#getConnection--) | 到服务器的连接。 |
| [getFolders()](#getFolders--) | 要恢复的文件夹。 |
| [getNumberOfAttemptsToRrepeat()](#getNumberOfAttemptsToRrepeat--) | 获取或设置定义重复失败操作尝试次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。 |
| [getOptions()](#getOptions--) | 恢复选项。 |
| [getRecursive()](#getRecursive--) | 指示也应恢复嵌套文件夹 |
| [getRemoveNonexistentFolders()](#getRemoveNonexistentFolders--) | 指示应删除在个人存储中没有对应文件夹的邮件文件夹 |
| [getRemoveNonexistentItems()](#getRemoveNonexistentItems--) | 指示应删除在个人存储中没有对应项的邮件项目 |
| [getRestoreConnection()](#getRestoreConnection--) | 获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [getState()](#getState--) | 状态。 |
| [getTimeoutBetweenAttempts()](#getTimeoutBetweenAttempts--) | 获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBeforeItemCallback(BeforeItemCallback value)](#setBeforeItemCallback-com.aspose.email.BeforeItemCallback-) | 当处理下一个项目（消息或文件夹）时调用的回调。 |
| [setCallback(System.AsyncCallback value)](#setCallback-com.aspose.ms.System.AsyncCallback-) | 引用在相应的异步操作完成时要调用的方法。 |
| [setConnection(IConnection value)](#setConnection-com.aspose.email.IConnection-) | 到服务器的连接。 |
| [setFolders(ImapFolderInfoCollection value)](#setFolders-com.aspose.email.ImapFolderInfoCollection-) | 要恢复的文件夹。 |
| [setNumberOfAttemptsToRrepeat(int value)](#setNumberOfAttemptsToRrepeat-int-) | 获取或设置定义重复失败操作尝试次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。 |
| [setOptions(int value)](#setOptions-int-) | 恢复选项。 |
| [setRecursive(boolean value)](#setRecursive-boolean-) | 指示也应恢复嵌套文件夹 |
| [setRemoveNonexistentFolders(boolean value)](#setRemoveNonexistentFolders-boolean-) | 指示应删除在个人存储中没有对应文件夹的邮件文件夹 |
| [setRemoveNonexistentItems(boolean value)](#setRemoveNonexistentItems-boolean-) | 指示应删除在个人存储中没有对应项的邮件项目 |
| [setRestoreConnection(boolean value)](#setRestoreConnection-boolean-) | 获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [setState(Object value)](#setState-java.lang.Object-) | 状态。 |
| [setTimeoutBetweenAttempts(int value)](#setTimeoutBetweenAttempts-int-) | 获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [toString()](#toString--) |  |
| [to_RestoreSettings(int options)](#to-RestoreSettings-int-) | 将可枚举选项转换为类 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImapRestoreSettingsAsync() {#ImapRestoreSettingsAsync--}
```
public ImapRestoreSettingsAsync()
```


初始化 RestoreSettingsAsync 类的新实例。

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
### getBeforeItemCallback() {#getBeforeItemCallback--}
```
public final BeforeItemCallback getBeforeItemCallback()
```


当处理下一个项目（消息或文件夹）时调用的回调。

**Returns:**
[BeforeItemCallback](../../com.aspose.email/beforeitemcallback)
### getCallback() {#getCallback--}
```
public final System.AsyncCallback getCallback()
```


引用在相应的异步操作完成时要调用的方法。

**Returns:**
com.aspose.ms.System.AsyncCallback
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConnection() {#getConnection--}
```
public final IConnection getConnection()
```


到服务器的连接。

**Returns:**
[IConnection](../../com.aspose.email/iconnection)
### getFolders() {#getFolders--}
```
public final ImapFolderInfoCollection getFolders()
```


要恢复的文件夹。

**Returns:**
[ImapFolderInfoCollection](../../com.aspose.email/imapfolderinfocollection)
### getNumberOfAttemptsToRrepeat() {#getNumberOfAttemptsToRrepeat--}
```
public final int getNumberOfAttemptsToRrepeat()
```


获取或设置定义重复失败操作的尝试次数的值。如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。例如，如果 FETCH 操作返回错误 AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端将再次尝试执行它。

**Returns:**
int
### getOptions() {#getOptions--}
```
public final int getOptions()
```


恢复选项。

**Returns:**
int
### getRecursive() {#getRecursive--}
```
public final boolean getRecursive()
```


指示也应恢复嵌套文件夹

**Returns:**
boolean
### getRemoveNonexistentFolders() {#getRemoveNonexistentFolders--}
```
public final boolean getRemoveNonexistentFolders()
```


指示应删除在个人存储中没有对应文件夹的邮件文件夹

**Returns:**
boolean
### getRemoveNonexistentItems() {#getRemoveNonexistentItems--}
```
public final boolean getRemoveNonexistentItems()
```


指示应删除在个人存储中没有对应项的邮件项目

**Returns:**
boolean
### getRestoreConnection() {#getRestoreConnection--}
```
public final boolean getRestoreConnection()
```


获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。

**Returns:**
boolean
### getState() {#getState--}
```
public final Object getState()
```


状态。

**Returns:**
java.lang.Object
### getTimeoutBetweenAttempts() {#getTimeoutBetweenAttempts--}
```
public final int getTimeoutBetweenAttempts()
```


获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。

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




### setBeforeItemCallback(BeforeItemCallback value) {#setBeforeItemCallback-com.aspose.email.BeforeItemCallback-}
```
public final void setBeforeItemCallback(BeforeItemCallback value)
```


当处理下一个项目（消息或文件夹）时调用的回调。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [BeforeItemCallback](../../com.aspose.email/beforeitemcallback) |  |

### setCallback(System.AsyncCallback value) {#setCallback-com.aspose.ms.System.AsyncCallback-}
```
public final void setCallback(System.AsyncCallback value)
```


引用在相应的异步操作完成时要调用的方法。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.AsyncCallback |  |

### setConnection(IConnection value) {#setConnection-com.aspose.email.IConnection-}
```
public final void setConnection(IConnection value)
```


到服务器的连接。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [IConnection](../../com.aspose.email/iconnection) |  |

### setFolders(ImapFolderInfoCollection value) {#setFolders-com.aspose.email.ImapFolderInfoCollection-}
```
public final void setFolders(ImapFolderInfoCollection value)
```


要恢复的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ImapFolderInfoCollection](../../com.aspose.email/imapfolderinfocollection) |  |

### setNumberOfAttemptsToRrepeat(int value) {#setNumberOfAttemptsToRrepeat-int-}
```
public final void setNumberOfAttemptsToRrepeat(int value)
```


获取或设置定义重复失败操作的尝试次数的值。如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。例如，如果 FETCH 操作返回错误 AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端将再次尝试执行它。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setOptions(int value) {#setOptions-int-}
```
public final void setOptions(int value)
```


恢复选项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setRecursive(boolean value) {#setRecursive-boolean-}
```
public final void setRecursive(boolean value)
```


指示也应恢复嵌套文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setRemoveNonexistentFolders(boolean value) {#setRemoveNonexistentFolders-boolean-}
```
public final void setRemoveNonexistentFolders(boolean value)
```


指示应删除在个人存储中没有对应文件夹的邮件文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setRemoveNonexistentItems(boolean value) {#setRemoveNonexistentItems-boolean-}
```
public final void setRemoveNonexistentItems(boolean value)
```


指示应删除在个人存储中没有对应项的邮件项目

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setRestoreConnection(boolean value) {#setRestoreConnection-boolean-}
```
public final void setRestoreConnection(boolean value)
```


获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setState(Object value) {#setState-java.lang.Object-}
```
public final void setState(Object value)
```


状态。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.Object |  |

### setTimeoutBetweenAttempts(int value) {#setTimeoutBetweenAttempts-int-}
```
public final void setTimeoutBetweenAttempts(int value)
```


获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### to_RestoreSettings(int options) {#to-RestoreSettings-int-}
```
public static ImapRestoreSettings to_RestoreSettings(int options)
```


将可枚举选项转换为类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 选项 | int | 要转换的选项 |

**Returns:**
[ImapRestoreSettings](../../com.aspose.email/imaprestoresettings)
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

