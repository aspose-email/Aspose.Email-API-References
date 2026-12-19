---
title: "BackupSettings"
second_title: "Aspose.Email for Java API 参考"
description: "类包含备份操作的选项。"
type: docs
weight: 78
url: /zh/java/com.aspose.email/backupsettings/
---

**Inheritance:**
java.lang.Object
```
public class BackupSettings
```

类包含备份操作的选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [BackupSettings()](#BackupSettings--) | 初始化一个新的 [BackupSettings](../../com.aspose.email/backupsettings) 类实例 |
| [BackupSettings(int options)](#BackupSettings-int-) | 初始化一个新的 [BackupSettings](../../com.aspose.email/backupsettings) 类实例 |
| [BackupSettings(boolean executeRecursively, boolean restoreConnection, int numberOfAttempts, int timeoutBetweenAttempts)](#BackupSettings-boolean-boolean-int-int-) | 初始化一个新的 [BackupSettings](../../com.aspose.email/backupsettings) 类实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefault()](#getDefault--) | 获取默认设置的 [BackupSettings](../../com.aspose.email/backupsettings) 类 |
| [getExecuteRecursively()](#getExecuteRecursively--) | 获取或设置定义是否递归执行备份的值 |
| [getNumberOfAttemptsToRrepeat()](#getNumberOfAttemptsToRrepeat--) | 获取或设置定义重复失败操作尝试次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。 |
| [getRestoreConnection()](#getRestoreConnection--) | 获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [getTimeoutBetweenAttempts()](#getTimeoutBetweenAttempts--) | 获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setExecuteRecursively(boolean value)](#setExecuteRecursively-boolean-) | 获取或设置定义是否递归执行备份的值 |
| [setNumberOfAttemptsToRrepeat(int value)](#setNumberOfAttemptsToRrepeat-int-) | 获取或设置定义重复失败操作尝试次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。 |
| [setRestoreConnection(boolean value)](#setRestoreConnection-boolean-) | 获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [setTimeoutBetweenAttempts(int value)](#setTimeoutBetweenAttempts-int-) | 获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [toString()](#toString--) |  |
| [to_BackupSettings(int options)](#to-BackupSettings-int-) | 将可枚举选项转换为类 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### BackupSettings() {#BackupSettings--}
```
public BackupSettings()
```


初始化一个新的 [BackupSettings](../../com.aspose.email/backupsettings) 类实例

### BackupSettings(int options) {#BackupSettings-int-}
```
public BackupSettings(int options)
```


初始化一个新的 [BackupSettings](../../com.aspose.email/backupsettings) 类实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 选项 | int | 枚举备份选项 |

### BackupSettings(boolean executeRecursively, boolean restoreConnection, int numberOfAttempts, int timeoutBetweenAttempts) {#BackupSettings-boolean-boolean-int-int-}
```
public BackupSettings(boolean executeRecursively, boolean restoreConnection, int numberOfAttempts, int timeoutBetweenAttempts)
```


初始化一个新的 [BackupSettings](../../com.aspose.email/backupsettings) 类实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| executeRecursively | boolean | 定义是否应递归执行备份 |
| restoreConnection | boolean | 定义在服务器强制关闭连接的情况下是否必须恢复连接 |
| numberOfAttempts | int | 定义重复失败操作的尝试次数 |
| timeoutBetweenAttempts | int | 定义再次执行操作之间的超时时间（毫秒） |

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
### getDefault() {#getDefault--}
```
public static BackupSettings getDefault()
```


获取默认设置的 [BackupSettings](../../com.aspose.email/backupsettings) 类

**Returns:**
[BackupSettings](../../com.aspose.email/backupsettings)
### getExecuteRecursively() {#getExecuteRecursively--}
```
public final boolean getExecuteRecursively()
```


获取或设置定义是否递归执行备份的值

**Returns:**
boolean
### getNumberOfAttemptsToRrepeat() {#getNumberOfAttemptsToRrepeat--}
```
public final int getNumberOfAttemptsToRrepeat()
```


获取或设置定义重复失败操作的尝试次数的值。如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。例如，如果 FETCH 操作返回错误 AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端将再次尝试执行它。

**Returns:**
int
### getRestoreConnection() {#getRestoreConnection--}
```
public final boolean getRestoreConnection()
```


获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。

**Returns:**
boolean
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




### setExecuteRecursively(boolean value) {#setExecuteRecursively-boolean-}
```
public final void setExecuteRecursively(boolean value)
```


获取或设置定义是否递归执行备份的值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setNumberOfAttemptsToRrepeat(int value) {#setNumberOfAttemptsToRrepeat-int-}
```
public final void setNumberOfAttemptsToRrepeat(int value)
```


获取或设置定义重复失败操作的尝试次数的值。如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端将根据定义的次数再次尝试该操作。例如，如果 FETCH 操作返回错误 AE\_1\_1\_0243 FETCH 219 (BODY) AE\_1\_1\_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端将再次尝试执行它。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setRestoreConnection(boolean value) {#setRestoreConnection-boolean-}
```
public final void setRestoreConnection(boolean value)
```


获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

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
### to_BackupSettings(int options) {#to-BackupSettings-int-}
```
public static BackupSettings to_BackupSettings(int options)
```


将可枚举选项转换为类

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 选项 | int | 要转换的选项 |

**Returns:**
[BackupSettings](../../com.aspose.email/backupsettings)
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

