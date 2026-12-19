---
title: "SmtpFailedRecipientException"
second_title: "Aspose.Email for Java API 参考"
description: "表示在指定收件人错误时产生的异常"
type: docs
weight: 677
url: /zh/java/com.aspose.email/smtpfailedrecipientexception/
---

**Inheritance:**
java.lang.Object, java.lang.Throwable, java.lang.Exception, java.lang.RuntimeException, com.aspose.ms.System.Exception, [com.aspose.email.AsposeException](../../com.aspose.email/asposeexception), [com.aspose.email.SmtpException](../../com.aspose.email/smtpexception)
```
public class SmtpFailedRecipientException extends SmtpException
```

表示在指定收件人错误时产生的异常
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SmtpFailedRecipientException()](#SmtpFailedRecipientException--) | 初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例 |
| [SmtpFailedRecipientException(String message)](#SmtpFailedRecipientException-java.lang.String-) | 初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例 |
| [SmtpFailedRecipientException(String message, Throwable innerException)](#SmtpFailedRecipientException-java.lang.String-java.lang.Throwable-) | 初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例 |
| [SmtpFailedRecipientException(int statusCode, String failedRecipient)](#SmtpFailedRecipientException-int-java.lang.String-) | 初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例 |
| [SmtpFailedRecipientException(int statusCode, String failedRecipient, String serverResponse)](#SmtpFailedRecipientException-int-java.lang.String-java.lang.String-) | 初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例 |
| [SmtpFailedRecipientException(String message, String failedRecipient, System.Exception innerException)](#SmtpFailedRecipientException-java.lang.String-java.lang.String-com.aspose.ms.System.Exception-) | 初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [addSuppressed(Throwable arg0)](#addSuppressed-java.lang.Throwable-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fillInStackTrace()](#fillInStackTrace--) |  |
| [getCause()](#getCause--) |  |
| [getClass()](#getClass--) |  |
| [getErrorDetails()](#getErrorDetails--) | 获取有关错误的额外信息 |
| [getFailedRecipient()](#getFailedRecipient--) | 失败的收件人 |
| [getInnerException()](#getInnerException--) |  |
| [getLocalizedMessage()](#getLocalizedMessage--) |  |
| [getMessage()](#getMessage--) | 获取描述当前异常的消息。 |
| [getOperationDetails()](#getOperationDetails--) | 获取有关错误的额外信息 |
| [getStackTrace()](#getStackTrace--) |  |
| [getStatusCode()](#getStatusCode--) | SMTP 状态码 |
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
| [setStatusCode(int value)](#setStatusCode-int-) | SMTP 状态码 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SmtpFailedRecipientException() {#SmtpFailedRecipientException--}
```
public SmtpFailedRecipientException()
```


初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例

### SmtpFailedRecipientException(String message) {#SmtpFailedRecipientException-java.lang.String-}
```
public SmtpFailedRecipientException(String message)
```


初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.String | 错误消息 |

### SmtpFailedRecipientException(String message, Throwable innerException) {#SmtpFailedRecipientException-java.lang.String-java.lang.Throwable-}
```
public SmtpFailedRecipientException(String message, Throwable innerException)
```


初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.String | 错误消息 |
| innerException | java.lang.Throwable | 导致当前异常的异常，或者如果未指定内部异常，则为空引用（Visual Basic 中的 Nothing）。 |

### SmtpFailedRecipientException(int statusCode, String failedRecipient) {#SmtpFailedRecipientException-int-java.lang.String-}
```
public SmtpFailedRecipientException(int statusCode, String failedRecipient)
```


初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| statusCode | int | 状态码 |
| failedRecipient | java.lang.String | 失败的收件人 |

### SmtpFailedRecipientException(int statusCode, String failedRecipient, String serverResponse) {#SmtpFailedRecipientException-int-java.lang.String-java.lang.String-}
```
public SmtpFailedRecipientException(int statusCode, String failedRecipient, String serverResponse)
```


初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| statusCode | int | 状态码 |
| failedRecipient | java.lang.String | 失败的收件人 |
| serverResponse | java.lang.String | 服务器响应 |

### SmtpFailedRecipientException(String message, String failedRecipient, System.Exception innerException) {#SmtpFailedRecipientException-java.lang.String-java.lang.String-com.aspose.ms.System.Exception-}
```
public SmtpFailedRecipientException(String message, String failedRecipient, System.Exception innerException)
```


初始化 [SmtpFailedRecipientException](../../com.aspose.email/smtpfailedrecipientexception) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.String | 错误消息 |
| failedRecipient | java.lang.String | 失败的收件人 |
| innerException | com.aspose.ms.System.Exception | 导致当前异常的异常，或者如果未指定内部异常，则为空引用（Visual Basic 中的 Nothing）。 |

### addSuppressed(Throwable arg0) {#addSuppressed-java.lang.Throwable-}
```
public final synchronized void addSuppressed(Throwable arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Throwable |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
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


获取有关错误的额外信息

**Returns:**
java.lang.Object
### getFailedRecipient() {#getFailedRecipient--}
```
public final String getFailedRecipient()
```


失败的收件人

**Returns:**
java.lang.String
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


获取描述当前异常的消息。

**Returns:**
java.lang.String
### getOperationDetails() {#getOperationDetails--}
```
public final SendMessagesResult getOperationDetails()
```


获取有关错误的额外信息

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


SMTP 状态码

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
| 参数 | 类型 | 描述 |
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.io.PrintStream |  |

### printStackTrace(PrintWriter arg0) {#printStackTrace-java.io.PrintWriter-}
```
public void printStackTrace(PrintWriter arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.io.PrintWriter |  |

### setStackTrace(StackTraceElement[] arg0) {#setStackTrace-java.lang.StackTraceElement---}
```
public void setStackTrace(StackTraceElement[] arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.StackTraceElement[] |  |

### setStatusCode(int value) {#setStatusCode-int-}
```
public final void setStatusCode(int value)
```


SMTP 状态码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```


返回表示当前对象的字符串。

**Returns:**
java.lang.String - 表示当前对象的字符串。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

