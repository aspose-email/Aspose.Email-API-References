---
title: "AsyncCommandResultEventArgs"
second_title: "Aspose.Email for Java API Reference"
description: "содержит данные события."
type: docs
weight: 64
url: /ru/java/com.aspose.email/asynccommandresulteventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class AsyncCommandResultEventArgs extends System.EventArgs
```

[AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs) is containing event data.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AsyncCommandResultEventArgs()](#AsyncCommandResultEventArgs--) | Инициализирует новый экземпляр класса [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs). |
| [AsyncCommandResultEventArgs(int result)](#AsyncCommandResultEventArgs-int-) | Инициализирует новый экземпляр класса [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs). |
| [AsyncCommandResultEventArgs(int result, Throwable error)](#AsyncCommandResultEventArgs-int-java.lang.Throwable-) | Инициализирует новый экземпляр класса [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs). |
## Поля

| Поле | Описание |
| --- | --- |
| [Empty](#Empty) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getError()](#getError--) | Ошибка операции |
| [getResult()](#getResult--) | Состояние операции |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AsyncCommandResultEventArgs() {#AsyncCommandResultEventArgs--}
```
public AsyncCommandResultEventArgs()
```


Инициализирует новый экземпляр класса [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs).

### AsyncCommandResultEventArgs(int result) {#AsyncCommandResultEventArgs-int-}
```
public AsyncCommandResultEventArgs(int result)
```


Инициализирует новый экземпляр класса [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| результат | int | Содержит результат операции |

### AsyncCommandResultEventArgs(int result, Throwable error) {#AsyncCommandResultEventArgs-int-java.lang.Throwable-}
```
public AsyncCommandResultEventArgs(int result, Throwable error)
```


Инициализирует новый экземпляр класса [AsyncCommandResultEventArgs](../../com.aspose.email/asynccommandresulteventargs).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| результат | int | Содержит состояние операции |
| ошибка | java.lang.Throwable | Содержит ошибку операции |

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


Ошибка операции

**Returns:**
java.lang.Throwable
### getResult() {#getResult--}
```
public final int getResult()
```


Состояние операции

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

