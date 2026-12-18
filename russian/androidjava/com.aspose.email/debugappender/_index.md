---
title: "DebugAppender"
second_title: "Aspose.Email for Android via Java API Reference"
description: "Представляет аппендер, который включён только при отладке."
type: docs
weight: 108
url: /ru/androidjava/com.aspose.email/debugappender/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.Appender](../../com.aspose.email/appender)
```
public class DebugAppender extends Appender
```

Представляет аппендер, который включён только при отладке.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [DebugAppender()](#DebugAppender--) | Инициализирует новый экземпляр класса [DebugAppender](../../com.aspose.email/debugappender). |
## Методы

| Метод | Описание |
| --- | --- |
| [append(LogEntry entry)](#append-com.aspose.email.LogEntry-) | Добавляет указанную запись журнала к аппендеру. |
| [appendHeader()](#appendHeader--) | Начинает файл журнала с определённого заголовка. |
| [close()](#close--) | Закрывает аппендер. |
| [dispose()](#dispose--) | Освобождает неуправляемые ресурсы, используемые Appender. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFormatter()](#getFormatter--) | Получает или задает форматировщик. |
| [hashCode()](#hashCode--) |  |
| [initialize()](#initialize--) | Инициализирует экземпляр аппендера. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFormatter(IFormatter value)](#setFormatter-com.aspose.email.IFormatter-) | Получает или задает форматировщик. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DebugAppender() {#DebugAppender--}
```
public DebugAppender()
```


Инициализирует новый экземпляр класса [DebugAppender](../../com.aspose.email/debugappender).

### append(LogEntry entry) {#append-com.aspose.email.LogEntry-}
```
public void append(LogEntry entry)
```


Добавляет указанную запись журнала к аппендеру.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| entry | [LogEntry](../../com.aspose.email/logentry) | Запись журнала. |

### appendHeader() {#appendHeader--}
```
public void appendHeader()
```


Начинает файл журнала с определённого заголовка.

### close() {#close--}
```
public void close()
```


Закрывает аппендер.

### dispose() {#dispose--}
```
public final void dispose()
```


Освобождает неуправляемые ресурсы, используемые Appender.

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
### getFormatter() {#getFormatter--}
```
public final IFormatter getFormatter()
```


Получает или задает форматировщик.

**Returns:**
[IFormatter](../../com.aspose.email/iformatter)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### initialize() {#initialize--}
```
public void initialize()
```


Инициализирует экземпляр аппендера.

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setFormatter(IFormatter value) {#setFormatter-com.aspose.email.IFormatter-}
```
public final void setFormatter(IFormatter value)
```


Получает или задает форматировщик.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [IFormatter](../../com.aspose.email/iformatter) |  |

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

