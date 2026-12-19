---
title: "SyncFolderResult"
second_title: "Aspose.Email for Java API Reference"
description: "Результат операции SyncFolder."
type: docs
weight: 694
url: /ru/java/com.aspose.email/syncfolderresult/
---

**Inheritance:**
java.lang.Object
```
public class SyncFolderResult
```

Результат операции SyncFolder.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getChangedFolders()](#getChangedFolders--) | Коллекция изменённых подпапок в указанной папке. |
| [getChangedItems()](#getChangedItems--) | Коллекция изменённых элементов в указанной папке. |
| [getClass()](#getClass--) |  |
| [getDeletedFolders()](#getDeletedFolders--) | Массив подпапок в указанной папке, которые были удалены. |
| [getDeletedItems()](#getDeletedItems--) | Массив элементов, которые были удалены. |
| [getNewFolders()](#getNewFolders--) | Коллекция новых подпапок в указанной папке. |
| [getNewItems()](#getNewItems--) | Коллекция новых элементов в указанной папке. |
| [getReadFlagChanged()](#getReadFlagChanged--) | Коллекция пар URI элемента и флага чтения для элементов, у которых флаг 'read' был изменён. |
| [getSyncObject()](#getSyncObject--) | Объект синхронизации для следующей операции синхронизации. |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getChangedFolders() {#getChangedFolders--}
```
public final ExchangeFolderInfoCollection getChangedFolders()
```


Коллекция изменённых подпапок в указанной папке.

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection)
### getChangedItems() {#getChangedItems--}
```
public final ExchangeMessageInfoCollection getChangedItems()
```


Коллекция изменённых элементов в указанной папке.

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


Массив подпапок в указанной папке, которые были удалены.

**Returns:**
java.lang.String[]
### getDeletedItems() {#getDeletedItems--}
```
public final String[] getDeletedItems()
```


Массив элементов, которые были удалены.

**Returns:**
java.lang.String[]
### getNewFolders() {#getNewFolders--}
```
public final ExchangeFolderInfoCollection getNewFolders()
```


Коллекция новых подпапок в указанной папке.

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection)
### getNewItems() {#getNewItems--}
```
public final ExchangeMessageInfoCollection getNewItems()
```


Коллекция новых элементов в указанной папке.

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### getReadFlagChanged() {#getReadFlagChanged--}
```
public final System.Collections.Generic.Dictionary<String,Boolean> getReadFlagChanged()
```


Коллекция пар URI элемента и флага чтения для элементов, у которых флаг 'read' был изменён.

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,java.lang.Boolean>
### getSyncObject() {#getSyncObject--}
```
public final SyncState getSyncObject()
```


Объект синхронизации для следующей операции синхронизации.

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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

