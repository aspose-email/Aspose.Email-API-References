---
title: "SmtpException"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет исключение, которое выбрасывается, когда SmtpClient не может завершить операцию."
type: docs
weight: 676
url: /ru/java/com.aspose.email/smtpexception/
---

**Inheritance:**
java.lang.Object, java.lang.Throwable, java.lang.Exception, java.lang.RuntimeException, com.aspose.ms.System.Exception, [com.aspose.email.AsposeException](../../com.aspose.email/asposeexception)
```
public class SmtpException extends AsposeException
```

Представляет исключение, которое выбрасывается, когда SmtpClient не может завершить операцию.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SmtpException(int statusCode)](#SmtpException-int-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException(int statusCode, String message)](#SmtpException-int-java.lang.String-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException()](#SmtpException--) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException(String message)](#SmtpException-java.lang.String-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException(String message, SendMessagesResult result)](#SmtpException-java.lang.String-com.aspose.email.SendMessagesResult-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException(String message, Throwable innerException)](#SmtpException-java.lang.String-java.lang.Throwable-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException(String message, Throwable innerException, MailMessage mailMessage)](#SmtpException-java.lang.String-java.lang.Throwable-com.aspose.email.MailMessage-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
| [SmtpException(String message, MailMessage mailMessage)](#SmtpException-java.lang.String-com.aspose.email.MailMessage-) | Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception) |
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
| [getOperationDetails()](#getOperationDetails--) | Получает дополнительную информацию об ошибке |
| [getStackTrace()](#getStackTrace--) |  |
| [getStatusCode()](#getStatusCode--) | Код состояния SMTP |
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
| [setStatusCode(int value)](#setStatusCode-int-) | Код состояния SMTP |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SmtpException(int statusCode) {#SmtpException-int-}
```
public SmtpException(int statusCode)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| statusCode | int | Код состояния SMTP |

### SmtpException(int statusCode, String message) {#SmtpException-int-java.lang.String-}
```
public SmtpException(int statusCode, String message)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| statusCode | int | Код состояния SMTP |
| сообщение | java.lang.String | Сообщение об ошибке |

### SmtpException() {#SmtpException--}
```
public SmtpException()
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

### SmtpException(String message) {#SmtpException-java.lang.String-}
```
public SmtpException(String message)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке |

### SmtpException(String message, SendMessagesResult result) {#SmtpException-java.lang.String-com.aspose.email.SendMessagesResult-}
```
public SmtpException(String message, SendMessagesResult result)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке |
| result | [SendMessagesResult](../../com.aspose.email/sendmessagesresult) | Результат операции |

### SmtpException(String message, Throwable innerException) {#SmtpException-java.lang.String-java.lang.Throwable-}
```
public SmtpException(String message, Throwable innerException)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке |
| innerException | java.lang.Throwable | Исключение, являющееся причиной текущего исключения, или null reference (Nothing в Visual Basic), если внутреннее исключение не указано. |

### SmtpException(String message, Throwable innerException, MailMessage mailMessage) {#SmtpException-java.lang.String-java.lang.Throwable-com.aspose.email.MailMessage-}
```
public SmtpException(String message, Throwable innerException, MailMessage mailMessage)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке |
| innerException | java.lang.Throwable | Исключение, являющееся причиной текущего исключения, или null reference (Nothing в Visual Basic), если внутреннее исключение не указано. |
| mailMessage | [MailMessage](../../com.aspose.email/mailmessage) |  |

### SmtpException(String message, MailMessage mailMessage) {#SmtpException-java.lang.String-com.aspose.email.MailMessage-}
```
public SmtpException(String message, MailMessage mailMessage)
```


Инициализирует новый экземпляр класса [SmtpException](../../com.aspose.email/smtpexception)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| сообщение | java.lang.String | Сообщение об ошибке |
| mailMessage | [MailMessage](../../com.aspose.email/mailmessage) |  |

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
### getOperationDetails() {#getOperationDetails--}
```
public final SendMessagesResult getOperationDetails()
```


Получает дополнительную информацию об ошибке

**Returns:**
[SendMessagesResult](../../com.aspose.email/sendmessagesresult)
### getStackTrace() {#getStackTrace--}
```
public StackTraceElement[] getStackTrace()
```




**Returns:**
java.lang.StackTraceElement[]
### getStatusCode() {#getStatusCode--}
```
public final int getStatusCode()
```


Код состояния SMTP

**Returns:**
int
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

### setStatusCode(int value) {#setStatusCode-int-}
```
public final void setStatusCode(int value)
```


Код состояния SMTP

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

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

