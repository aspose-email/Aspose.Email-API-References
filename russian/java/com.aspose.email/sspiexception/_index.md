---
title: "SSPIException"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет ошибки, возникающие во время выполнения SSPI."
type: docs
weight: 647
url: /ru/java/com.aspose.email/sspiexception/
---

**Inheritance:**
java.lang.Object, java.lang.Throwable, java.lang.Exception, java.lang.RuntimeException, com.aspose.ms.System.Exception, [com.aspose.email.AsposeException](../../com.aspose.email/asposeexception)
```
public class SSPIException extends AsposeException
```

Представляет ошибки, возникающие во время выполнения SSPI.

1
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SSPIException(String message)](#SSPIException-java.lang.String-) | Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с указанным сообщением об ошибке. |
| [SSPIException(String format, Object[] parameters)](#SSPIException-java.lang.String-java.lang.Object...-) | Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с указанным сообщением об ошибке. |
| [SSPIException()](#SSPIException--) | Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception). |
| [SSPIException(String message, System.Exception innerException)](#SSPIException-java.lang.String-com.aspose.ms.System.Exception-) | Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с указанным сообщением об ошибке и ссылкой на внутреннее исключение, являющееся причиной данного исключения. |
| [SSPIException(System.Exception innerException)](#SSPIException-com.aspose.ms.System.Exception-) | Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с ссылкой на внутреннее исключение, которое является причиной данного исключения. |
## Методы

| Метод | Описание |
| --- | --- |
| [addSuppressed(Throwable arg0)](#addSuppressed-java.lang.Throwable-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fillInStackTrace()](#fillInStackTrace--) |  |
| [getCause()](#getCause--) |  |
| [getClass()](#getClass--) |  |
| [getErrorCode()](#getErrorCode--) | Возвращает код ошибки. |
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
### SSPIException(String message) {#SSPIException-java.lang.String-}
```
public SSPIException(String message)
```


Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с указанным сообщением об ошибке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение, описывающее ошибку. |

### SSPIException(String format, Object[] parameters) {#SSPIException-java.lang.String-java.lang.Object...-}
```
public SSPIException(String format, Object[] parameters)
```


Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с указанным сообщением об ошибке.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| format | java.lang.String | Формат сообщения. |
| параметры | java.lang.Object[] | Параметры формата. |

### SSPIException() {#SSPIException--}
```
public SSPIException()
```


Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception).

### SSPIException(String message, System.Exception innerException) {#SSPIException-java.lang.String-com.aspose.ms.System.Exception-}
```
public SSPIException(String message, System.Exception innerException)
```


Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с указанным сообщением об ошибке и ссылкой на внутреннее исключение, являющееся причиной данного исключения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке, объясняющее причину исключения. |
| innerException | com.aspose.ms.System.Exception | Исключение, являющееся причиной текущего исключения, или null reference (Nothing в Visual Basic), если внутреннее исключение не указано. |

### SSPIException(System.Exception innerException) {#SSPIException-com.aspose.ms.System.Exception-}
```
public SSPIException(System.Exception innerException)
```


Инициализирует новый экземпляр класса [SSPIException](../../com.aspose.email/sspiexception) с ссылкой на внутреннее исключение, которое является причиной данного исключения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| innerException | com.aspose.ms.System.Exception | Исключение, являющееся причиной текущего исключения, или null reference (Nothing в Visual Basic), если внутреннее исключение не указано. |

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
### getErrorCode() {#getErrorCode--}
```
public final int getErrorCode()
```


Возвращает код ошибки.

**Returns:**
int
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

