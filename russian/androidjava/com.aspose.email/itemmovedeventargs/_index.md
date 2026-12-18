---
title: "ItemMovedEventArgs"
second_title: "Aspose.Email for Android via Java API Reference"
description: "Предоставляет данные для события"
type: docs
weight: 169
url: /ru/androidjava/com.aspose.email/itemmovedeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ItemMovedEventArgs extends System.EventArgs
```

Предоставляет данные для события [FolderInfo.ItemMovedDelegate](../../com.aspose.email/folderinfo\#ItemMovedDelegate) event
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ItemMovedEventArgs(MessageInfo message)](#ItemMovedEventArgs-com.aspose.email.MessageInfo-) | Инициализирует новый экземпляр класса [ItemMovedEventArgs](../../com.aspose.email/itemmovedeventargs) class. |
| [ItemMovedEventArgs(FolderInfo folder)](#ItemMovedEventArgs-com.aspose.email.FolderInfo-) | Инициализирует новый экземпляр класса [ItemMovedEventArgs](../../com.aspose.email/itemmovedeventargs) class. |
| [ItemMovedEventArgs(String entryId, MapiPropertyCollection properties)](#ItemMovedEventArgs-java.lang.String-com.aspose.email.MapiPropertyCollection-) | Инициализирует новый экземпляр класса [ItemMovedEventArgs](../../com.aspose.email/itemmovedeventargs) class. |
## Поля

| Поле | Описание |
| --- | --- |
| [Empty](#Empty) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDestinationFolder()](#getDestinationFolder--) | Получает целевую папку. |
| [getEntryId()](#getEntryId--) | Получает строку, представляющую EntryId перемещённого сообщения. |
| [getItemProperties()](#getItemProperties--) | Получает свойства элемента, который был перемещён. |
| [hashCode()](#hashCode--) |  |
| [isFolder()](#isFolder--) | Возвращает true, если запись относится к папке |
| [isMessage()](#isMessage--) | Возвращает true, если запись относится к сообщению |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ItemMovedEventArgs(MessageInfo message) {#ItemMovedEventArgs-com.aspose.email.MessageInfo-}
```
public ItemMovedEventArgs(MessageInfo message)
```


Инициализирует новый экземпляр класса [ItemMovedEventArgs](../../com.aspose.email/itemmovedeventargs) class.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MessageInfo](../../com.aspose.email/messageinfo) | Сообщение. |

### ItemMovedEventArgs(FolderInfo folder) {#ItemMovedEventArgs-com.aspose.email.FolderInfo-}
```
public ItemMovedEventArgs(FolderInfo folder)
```


Инициализирует новый экземпляр класса [ItemMovedEventArgs](../../com.aspose.email/itemmovedeventargs) class.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | [FolderInfo](../../com.aspose.email/folderinfo) | Папка. |

### ItemMovedEventArgs(String entryId, MapiPropertyCollection properties) {#ItemMovedEventArgs-java.lang.String-com.aspose.email.MapiPropertyCollection-}
```
public ItemMovedEventArgs(String entryId, MapiPropertyCollection properties)
```


Инициализирует новый экземпляр класса [ItemMovedEventArgs](../../com.aspose.email/itemmovedeventargs) class.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | java.lang.String | Идентификатор записи. |
| properties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | Свойства. |

### Empty {#Empty}
```
public static final System.EventArgs Empty
```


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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDestinationFolder() {#getDestinationFolder--}
```
public final FolderInfo getDestinationFolder()
```


Получает целевую папку.

Значение: Папка назначения.

**Returns:**
[FolderInfo](../../com.aspose.email/folderinfo)
### getEntryId() {#getEntryId--}
```
public final String getEntryId()
```


Получает строку, представляющую EntryId перемещённого сообщения.

Значение: Идентификатор записи.

**Returns:**
java.lang.String
### getItemProperties() {#getItemProperties--}
```
public final MapiPropertyCollection getItemProperties()
```


Получает свойства элемента, который был перемещён.

Значение: Сообщение.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFolder() {#isFolder--}
```
public final boolean isFolder()
```


Возвращает true, если запись относится к папке

**Returns:**
boolean
### isMessage() {#isMessage--}
```
public final boolean isMessage()
```


Возвращает true, если запись относится к сообщению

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

