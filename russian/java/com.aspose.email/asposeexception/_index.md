---
title: "AsposeException"
second_title: "Aspose.Email for Java API Reference"
description: "Базовый тип исключения для Aspose.Email. Представляет ошибки, возникающие во время выполнения приложения."
type: docs
weight: 56
url: /ru/java/com.aspose.email/asposeexception/
---

**Inheritance:**
java.lang.Object, java.lang.Throwable, java.lang.Exception, java.lang.RuntimeException, com.aspose.ms.System.Exception
```
public class AsposeException extends System.Exception
```

Базовый тип исключения для Aspose.Email представляет ошибки, которые возникают во время выполнения приложения.

1
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AsposeException()](#AsposeException--) | Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception). |
| [AsposeException(String message)](#AsposeException-java.lang.String-) | Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с указанным сообщением об ошибке. |
| [AsposeException(String format, Object[] parameters)](#AsposeException-java.lang.String-java.lang.Object...-) | Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с указанным сообщением об ошибке. |
| [AsposeException(String format, String parameter)](#AsposeException-java.lang.String-java.lang.String-) |  |
| [AsposeException(String message, Throwable innerException)](#AsposeException-java.lang.String-java.lang.Throwable-) | Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с указанным сообщением об ошибке и ссылкой на внутреннее исключение, являющееся причиной данного исключения. |
| [AsposeException(Throwable innerException)](#AsposeException-java.lang.Throwable-) | Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с ссылкой на внутреннее исключение, которое является причиной этого исключения. |
## Методы

| Метод | Описание |
| --- | --- |
| [addSuppressed(Throwable arg0)](#addSuppressed-java.lang.Throwable-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fillInStackTrace()](#fillInStackTrace--) |  |
| [getCause()](#getCause--) |  |
| [getClass()](#getClass--) |  |
| [getErrorDetails()](#getErrorDetails--) | Получает дополнительную информацию об ошибке |
| [getInnerException()](#getInnerException--) |  |
| [getLocalizedMessage()](#getLocalizedMessage--) |  |
| [getMessage()](#getMessage--) | Получает сообщение, описывающее текущее исключение. |
| [getStackTrace()](#getStackTrace--) |  |
| [getSuppressed()](#getSuppressed--) |  |
| [getType()](#getType--) |  |
| [hashCode()](#hashCode--) |  |
| [initCause(Throwable arg0)](#initCause-java.lang.Throwable-) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [printStackTrace()](#printStackTrace--) |  |
| [printStackTrace(PrintStream arg0)](#printStackTrace-java.io.PrintStream-) |  |
| [printStackTrace(PrintWriter arg0)](#printStackTrace-java.io.PrintWriter-) |  |
| [setStackTrace(StackTraceElement[] arg0)](#setStackTrace-java.lang.StackTraceElement---) |  |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AsposeException() {#AsposeException--}
```
public AsposeException()
```


Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception).

### AsposeException(String message) {#AsposeException-java.lang.String-}
```
public AsposeException(String message)
```


Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с указанным сообщением об ошибке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение, описывающее ошибку. |

### AsposeException(String format, Object[] parameters) {#AsposeException-java.lang.String-java.lang.Object...-}
```
public AsposeException(String format, Object[] parameters)
```


Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с указанным сообщением об ошибке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| format | java.lang.String | Формат сообщения. |
| параметры | java.lang.Object[] | Параметры формата. |

### AsposeException(String format, String parameter) {#AsposeException-java.lang.String-java.lang.String-}
```
public AsposeException(String format, String parameter)
```


**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| format | java.lang.String |  |
| параметр | java.lang.String |  |

### AsposeException(String message, Throwable innerException) {#AsposeException-java.lang.String-java.lang.Throwable-}
```
public AsposeException(String message, Throwable innerException)
```


Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с указанным сообщением об ошибке и ссылкой на внутреннее исключение, являющееся причиной данного исключения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке, объясняющее причину исключения. |
| innerException | java.lang.Throwable | Исключение, являющееся причиной текущего исключения, или null reference (Nothing в Visual Basic), если внутреннее исключение не указано. |

### AsposeException(Throwable innerException) {#AsposeException-java.lang.Throwable-}
```
public AsposeException(Throwable innerException)
```


Инициализирует новый экземпляр класса [AsposeException](../../com.aspose.email/asposeexception) с ссылкой на внутреннее исключение, которое является причиной этого исключения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| innerException | java.lang.Throwable | Исключение, являющееся причиной текущего исключения, или null reference (Nothing в Visual Basic), если внутреннее исключение не указано. |

### addSuppressed(Throwable arg0) {#addSuppressed-java.lang.Throwable-}
```
public final synchronized void addSuppressed(Throwable arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Throwable |  |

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
### fillInStackTrace() {#fillInStackTrace--}
```
public synchronized Throwable fillInStackTrace()
```




**Returns:**
java.lang.Throwable
### getCause() {#getCause--}
```
public synchronized Throwable getCause()
```




**Returns:**
java.lang.Throwable
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getErrorDetails() {#getErrorDetails--}
```
public final Object getErrorDetails()
```


Получает дополнительную информацию об ошибке

**Returns:**
java.lang.Object
### getInnerException() {#getInnerException--}
```
public Throwable getInnerException()
```




**Returns:**
java.lang.Throwable
### getLocalizedMessage() {#getLocalizedMessage--}
```
public String getLocalizedMessage()
```




**Returns:**
java.lang.String
### getMessage() {#getMessage--}
```
public String getMessage()
```


Получает сообщение, описывающее текущее исключение.

**Returns:**
java.lang.String
### getStackTrace() {#getStackTrace--}
```
public StackTraceElement[] getStackTrace()
```




**Returns:**
java.lang.StackTraceElement[]
### getSuppressed() {#getSuppressed--}
```
public final synchronized Throwable[] getSuppressed()
```




**Returns:**
java.lang.Throwable[]
### getType() {#getType--}
```
public System.Type getType()
```




**Returns:**
com.aspose.ms.System.Type
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### initCause(Throwable arg0) {#initCause-java.lang.Throwable-}
```
public synchronized Throwable initCause(Throwable arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Throwable |  |

**Returns:**
java.lang.Throwable
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### printStackTrace() {#printStackTrace--}
```
public void printStackTrace()
```




### printStackTrace(PrintStream arg0) {#printStackTrace-java.io.PrintStream-}
```
public void printStackTrace(PrintStream arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.io.PrintStream |  |

### printStackTrace(PrintWriter arg0) {#printStackTrace-java.io.PrintWriter-}
```
public void printStackTrace(PrintWriter arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.io.PrintWriter |  |

### setStackTrace(StackTraceElement[] arg0) {#setStackTrace-java.lang.StackTraceElement---}
```
public void setStackTrace(StackTraceElement[] arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.StackTraceElement[] |  |

### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую текущий объект.

**Returns:**
java.lang.String - Строка, представляющая текущий объект.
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

