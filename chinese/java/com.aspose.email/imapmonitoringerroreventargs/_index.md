---
title: "ImapMonitoringErrorEventArgs"
second_title: "Aspose.Email for Java API 参考"
description: "类包含监控错误事件数据。"
type: docs
weight: 336
url: /zh/java/com.aspose.email/imapmonitoringerroreventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ImapMonitoringErrorEventArgs extends System.EventArgs
```

类包含监控错误事件数据。
## 字段

| 字段 | 描述 |
| --- | --- |
| [Empty](#Empty) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getError()](#getError--) | IMAP 监控错误。 |
| [getFolderName()](#getFolderName--) | 用于监控操作的指定文件夹。 |
| [getMonitoringState()](#getMonitoringState--) | 保存文件夹监控状态。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Empty {#Empty}
```
public static final System.EventArgs Empty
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getError() {#getError--}
```
public final Throwable getError()
```


IMAP 监控错误。

**Returns:**
java.lang.Throwable
### getFolderName() {#getFolderName--}
```
public final String getFolderName()
```


用于监控操作的指定文件夹。

**Returns:**
java.lang.String
### getMonitoringState() {#getMonitoringState--}
```
public final IImapMonitoringState getMonitoringState()
```


保存文件夹监控状态。此对象可用于在错误发生后从停止的地方恢复文件夹监控。使用 ImapClient.resumeMonitoring 方法。

**Returns:**
[IImapMonitoringState](../../com.aspose.email/iimapmonitoringstate)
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

