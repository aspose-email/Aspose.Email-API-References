---
title: "ImapMonitoringEventArgs"
second_title: "Aspose.Email for Java API Reference"
description: "Класс содержит данные события мониторинга."
type: docs
weight: 338
url: /ru/java/com.aspose.email/imapmonitoringeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ImapMonitoringEventArgs extends System.EventArgs
```

Класс содержит данные события мониторинга.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ImapMonitoringEventArgs(String folderName, ImapMessageInfo[] newMessages, ImapMessageInfo[] deletedMessages)](#ImapMonitoringEventArgs-java.lang.String-com.aspose.email.ImapMessageInfo---com.aspose.email.ImapMessageInfo---) | Инициализирует новый экземпляр класса [ImapMonitoringEventArgs](../../com.aspose.email/imapmonitoringeventargs) |
## Поля

| Поле | Описание |
| --- | --- |
| [Empty](#Empty) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeletedMessages()](#getDeletedMessages--) | Получает удалённые сообщения |
| [getFolderName()](#getFolderName--) | Получает указанный каталог для операции мониторинга. |
| [getNewMessages()](#getNewMessages--) | Получает новые сообщения |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImapMonitoringEventArgs(String folderName, ImapMessageInfo[] newMessages, ImapMessageInfo[] deletedMessages) {#ImapMonitoringEventArgs-java.lang.String-com.aspose.email.ImapMessageInfo---com.aspose.email.ImapMessageInfo---}
```
public ImapMonitoringEventArgs(String folderName, ImapMessageInfo[] newMessages, ImapMessageInfo[] deletedMessages)
```


Инициализирует новый экземпляр класса [ImapMonitoringEventArgs](../../com.aspose.email/imapmonitoringeventargs)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| folderName | java.lang.String | указанный каталог для операции мониторинга |
| newMessages | [ImapMessageInfo\[\]](../../com.aspose.email/imapmessageinfo) | Содержит информацию о новых сообщениях |
| deletedMessages | [ImapMessageInfo\[\]](../../com.aspose.email/imapmessageinfo) | Содержит информацию об удалённых сообщениях |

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
### getDeletedMessages() {#getDeletedMessages--}
```
public final ImapMessageInfo[] getDeletedMessages()
```


Получает удалённые сообщения

**Returns:**
com.aspose.email.ImapMessageInfo[]
### getFolderName() {#getFolderName--}
```
public final String getFolderName()
```


Получает указанный каталог для операции мониторинга.

**Returns:**
java.lang.String
### getNewMessages() {#getNewMessages--}
```
public final ImapMessageInfo[] getNewMessages()
```


Получает новые сообщения

**Returns:**
com.aspose.email.ImapMessageInfo[]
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

