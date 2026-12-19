---
title: "ServerNotificationEventArgs"
second_title: "Aspose.Email for Java API Reference"
description: "Содержит данные события для уведомления сервера."
type: docs
weight: 666
url: /ru/java/com.aspose.email/servernotificationeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ServerNotificationEventArgs extends System.EventArgs
```

Содержит данные события для уведомления сервера.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ServerNotificationEventArgs(int folder, int eventTypes)](#ServerNotificationEventArgs-int-int-) | Инициализирует новый экземпляр класса [ServerNotificationEventArgs](../../com.aspose.email/servernotificationeventargs) |
## Поля

| Поле | Описание |
| --- | --- |
| [Empty](#Empty) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getEventTypes()](#getEventTypes--) | Указывает тип события |
| [getFolder()](#getFolder--) | Указывает известную папку сервера Exchange. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ServerNotificationEventArgs(int folder, int eventTypes) {#ServerNotificationEventArgs-int-int-}
```
public ServerNotificationEventArgs(int folder, int eventTypes)
```


Инициализирует новый экземпляр класса [ServerNotificationEventArgs](../../com.aspose.email/servernotificationeventargs)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folder | int | Указывает известные папки сервера Exchange. |
| eventTypes | int | Указывает тип события |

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
### getEventTypes() {#getEventTypes--}
```
public final int getEventTypes()
```


Указывает тип события

**Returns:**
int
### getFolder() {#getFolder--}
```
public final int getFolder()
```


Указывает известную папку сервера Exchange.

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

