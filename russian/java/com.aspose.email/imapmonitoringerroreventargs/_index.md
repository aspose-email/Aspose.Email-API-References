---
title: "ImapMonitoringErrorEventArgs"
second_title: "Aspose.Email for Java API Reference"
description: "Класс содержит данные события ошибки мониторинга."
type: docs
weight: 336
url: /ru/java/com.aspose.email/imapmonitoringerroreventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ImapMonitoringErrorEventArgs extends System.EventArgs
```

Класс содержит данные события ошибки мониторинга.
## Поля

| Поле | Описание |
| --- | --- |
| [Empty](#Empty) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getError()](#getError--) | Ошибка мониторинга IMAP. |
| [getFolderName()](#getFolderName--) | Указана папка для операции мониторинга. |
| [getMonitoringState()](#getMonitoringState--) | Содержит состояние мониторинга папки. |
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
### getError() {#getError--}
```
public final Throwable getError()
```


Ошибка мониторинга IMAP.

**Returns:**
java.lang.Throwable
### getFolderName() {#getFolderName--}
```
public final String getFolderName()
```


Указана папка для операции мониторинга.

**Returns:**
java.lang.String
### getMonitoringState() {#getMonitoringState--}
```
public final IImapMonitoringState getMonitoringState()
```


Содержит состояние мониторинга папки. Этот объект можно использовать для возобновления мониторинга папки с места, где он остановился из‑за ошибки. Используйте метод ImapClient.resumeMonitoring.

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

