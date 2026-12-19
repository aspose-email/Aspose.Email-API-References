---
title: "SyncFolderResult"
second_title: "Aspose.Email for Java API 参考"
description: "SyncFolder 操作的结果"
type: docs
weight: 694
url: /zh/java/com.aspose.email/syncfolderresult/
---

**Inheritance:**
java.lang.Object
```
public class SyncFolderResult
```

SyncFolder 操作的结果
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getChangedFolders()](#getChangedFolders--) | 指定文件夹中已更改的子文件夹集合。 |
| [getChangedItems()](#getChangedItems--) | 指定文件夹中已更改的项目集合。 |
| [getClass()](#getClass--) |  |
| [getDeletedFolders()](#getDeletedFolders--) | 已删除的指定文件夹中子文件夹的数组。 |
| [getDeletedItems()](#getDeletedItems--) | 已删除的项目数组。 |
| [getNewFolders()](#getNewFolders--) | 指定文件夹中新子文件夹的集合。 |
| [getNewItems()](#getNewItems--) | 指定文件夹中新项目的集合。 |
| [getReadFlagChanged()](#getReadFlagChanged--) | 已更改 'read' 标志的项目的项 URI 与读取标志的配对集合。 |
| [getSyncObject()](#getSyncObject--) | 下一次同步操作的同步对象。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getChangedFolders() {#getChangedFolders--}
```
public final ExchangeFolderInfoCollection getChangedFolders()
```


指定文件夹中已更改的子文件夹集合。

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection)
### getChangedItems() {#getChangedItems--}
```
public final ExchangeMessageInfoCollection getChangedItems()
```


指定文件夹中已更改的项目集合。

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDeletedFolders() {#getDeletedFolders--}
```
public final String[] getDeletedFolders()
```


已删除的指定文件夹中子文件夹的数组。

**Returns:**
java.lang.String[]
### getDeletedItems() {#getDeletedItems--}
```
public final String[] getDeletedItems()
```


已删除的项目数组。

**Returns:**
java.lang.String[]
### getNewFolders() {#getNewFolders--}
```
public final ExchangeFolderInfoCollection getNewFolders()
```


指定文件夹中新子文件夹的集合。

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection)
### getNewItems() {#getNewItems--}
```
public final ExchangeMessageInfoCollection getNewItems()
```


指定文件夹中新项目的集合。

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### getReadFlagChanged() {#getReadFlagChanged--}
```
public final System.Collections.Generic.Dictionary<String,Boolean> getReadFlagChanged()
```


已更改 'read' 标志的项目的项 URI 与读取标志的配对集合。

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,java.lang.Boolean>
### getSyncObject() {#getSyncObject--}
```
public final SyncState getSyncObject()
```


下一次同步操作的同步对象。

**Returns:**
[SyncState](../../com.aspose.email/syncstate)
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

