---
title: "AutodiscoverServiceBase"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет абстрактную привязку к сервису Autodiscover."
type: docs
weight: 76
url: /ru/java/com.aspose.email/autodiscoverservicebase/
---

**Inheritance:**
java.lang.Object
```
public abstract class AutodiscoverServiceBase
```

Представляет абстрактную привязку к сервису Autodiscover.
## Поля

| Поле | Описание |
| --- | --- |
| [OnSerializeCustomSoapHeaders](#OnSerializeCustomSoapHeaders) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAcceptGzipEncoding()](#getAcceptGzipEncoding--) | Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [getClass()](#getClass--) |  |
| [getClientRequestId()](#getClientRequestId--) | Получает или задает идентификатор запроса. |
| [getConnectionGroupName()](#getConnectionGroupName--) | Получает или задает имя группы соединений для запроса. |
| [getCredentials()](#getCredentials--) | Получает или задает учетные данные, используемые для аутентификации в Exchange Web Services. |
| [getHttpHeaders()](#getHttpHeaders--) | Получает коллекцию HTTP-заголовков, которые будут отправляться с каждым запросом к EWS. |
| [getHttpResponseHeaders()](#getHttpResponseHeaders--) | Получает коллекцию HTTP-заголовков из последнего ответа. |
| [getKeepAlive()](#getKeepAlive--) | Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getPreAuthenticate()](#getPreAuthenticate--) | Получает или задает значение, указывающее, следует ли выполнять предварительную HTTP-аутентификацию. |
| [getRequestedServerVersion()](#getRequestedServerVersion--) | Получает запрошенную версию сервера. |
| [getReturnClientRequestId()](#getReturnClientRequestId--) | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [getSendClientLatencies()](#getSendClientLatencies--) | Получает или задает значение, указывающее, отправляется ли информация о задержке клиента на сервер. |
| [getServerInfo()](#getServerInfo--) | Получает информацию, связанную с сервером, обработавшим последний запрос. |
| [getTimeout()](#getTimeout--) | Получает или задает тайм-аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | Получает или задает значение, указывающее, должны ли использоваться учетные данные пользователя, в данный момент вошедшего в Windows, для аутентификации в Exchange Web Services. |
| [getUserAgent()](#getUserAgent--) | Получает или задает пользовательский агент. |
| [getWebProxy()](#getWebProxy--) | Получает или задает веб‑прокси, который следует использовать при отправке запросов к EWS. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAcceptGzipEncoding(boolean value)](#setAcceptGzipEncoding-boolean-) | Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [setClientRequestId(String value)](#setClientRequestId-java.lang.String-) | Получает или задает идентификатор запроса. |
| [setConnectionGroupName(String value)](#setConnectionGroupName-java.lang.String-) | Получает или задает имя группы соединений для запроса. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Получает или задает учетные данные, используемые для аутентификации в Exchange Web Services. |
| [setKeepAlive(boolean value)](#setKeepAlive-boolean-) | Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setPreAuthenticate(boolean value)](#setPreAuthenticate-boolean-) | Получает или задает значение, указывающее, следует ли выполнять предварительную HTTP-аутентификацию. |
| [setReturnClientRequestId(boolean value)](#setReturnClientRequestId-boolean-) | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [setSendClientLatencies(boolean value)](#setSendClientLatencies-boolean-) | Получает или задает значение, указывающее, отправляется ли информация о задержке клиента на сервер. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает тайм-аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | Получает или задает значение, указывающее, должны ли использоваться учетные данные пользователя, в данный момент вошедшего в Windows, для аутентификации в Exchange Web Services. |
| [setUserAgent(String value)](#setUserAgent-java.lang.String-) | Получает или задает пользовательский агент. |
| [setWebProxy(System.Net.IWebProxy value)](#setWebProxy-com.aspose.ms.System.Net.IWebProxy-) | Получает или задает веб‑прокси, который следует использовать при отправке запросов к EWS. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### OnSerializeCustomSoapHeaders {#OnSerializeCustomSoapHeaders}
```
public final Event<AutodiscoverServiceBase.CustomXmlSerializationDelegate> OnSerializeCustomSoapHeaders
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
### getAcceptGzipEncoding() {#getAcceptGzipEncoding--}
```
public final boolean getAcceptGzipEncoding()
```


Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip.

--------------------

Это значение сообщает серверу, что клиент способен обрабатывать кодировку сжатия GZip. Сервер будет отправлять сжатый Gzip‑контент только если он настроен на это.

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientRequestId() {#getClientRequestId--}
```
public final String getClientRequestId()
```


Получает или задает идентификатор запроса.

**Returns:**
java.lang.String
### getConnectionGroupName() {#getConnectionGroupName--}
```
public final String getConnectionGroupName()
```


Получает или задает имя группы соединений для запроса.

**Returns:**
java.lang.String
### getCredentials() {#getCredentials--}
```
public final System.Net.ICredentials getCredentials()
```


Получает или задает учетные данные, используемые для аутентификации в Exchange Web Services. Установка свойства Credentials автоматически устанавливает UseDefaultCredentials в false.

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getHttpHeaders() {#getHttpHeaders--}
```
public final System.Collections.Generic.IGenericDictionary<String,String> getHttpHeaders()
```


Получает коллекцию HTTP-заголовков, которые будут отправляться с каждым запросом к EWS.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.String,java.lang.String>
### getHttpResponseHeaders() {#getHttpResponseHeaders--}
```
public final System.Collections.Generic.IGenericDictionary<String,String> getHttpResponseHeaders()
```


Получает коллекцию HTTP-заголовков из последнего ответа.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.String,java.lang.String>
### getKeepAlive() {#getKeepAlive--}
```
public final boolean getKeepAlive()
```


Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive.

**Returns:**
boolean
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getPreAuthenticate() {#getPreAuthenticate--}
```
public final boolean getPreAuthenticate()
```


Получает или задает значение, указывающее, следует ли выполнять предварительную HTTP-аутентификацию.

**Returns:**
boolean
### getRequestedServerVersion() {#getRequestedServerVersion--}
```
public final int getRequestedServerVersion()
```


Получает запрошенную версию сервера.

Значение: Запрошенная версия сервера.

**Returns:**
int
### getReturnClientRequestId() {#getReturnClientRequestId--}
```
public final boolean getReturnClientRequestId()
```


Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса.

**Returns:**
boolean
### getSendClientLatencies() {#getSendClientLatencies--}
```
public final boolean getSendClientLatencies()
```


Получает или задает значение, указывающее, отправляется ли информация о задержке клиента на сервер.

**Returns:**
boolean
### getServerInfo() {#getServerInfo--}
```
public final ServerVersionInfo getServerInfo()
```


Получает информацию, связанную с сервером, обработавшим последний запрос. Будет null, если запросы не обрабатывались.

**Returns:**
com.microsoft.schemas.exchange.services._2006.types.ServerVersionInfo
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Получает или задает тайм-аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. По умолчанию 100000.

**Returns:**
int
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Returns:**
boolean
### getUseDefaultCredentials() {#getUseDefaultCredentials--}
```
public final boolean getUseDefaultCredentials()
```


Получает или задает значение, указывающее, должны ли использоваться учетные данные пользователя, в данный момент вошедшего в Windows, для аутентификации в Exchange Web Services. Установка UseDefaultCredentials в true автоматически устанавливает свойство Credentials в null.

**Returns:**
boolean
### getUserAgent() {#getUserAgent--}
```
public final String getUserAgent()
```


Получает или задает пользовательский агент.

Значение: Пользовательский агент.

**Returns:**
java.lang.String
### getWebProxy() {#getWebProxy--}
```
public final System.Net.IWebProxy getWebProxy()
```


Получает или задает веб‑прокси, который следует использовать при отправке запросов к EWS. Установите это свойство в null, чтобы использовать прокси по умолчанию.

**Returns:**
com.aspose.ms.System.Net.IWebProxy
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




### setAcceptGzipEncoding(boolean value) {#setAcceptGzipEncoding-boolean-}
```
public final void setAcceptGzipEncoding(boolean value)
```


Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip.

--------------------

Это значение сообщает серверу, что клиент способен обрабатывать кодировку сжатия GZip. Сервер будет отправлять сжатый Gzip‑контент только если он настроен на это.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setClientRequestId(String value) {#setClientRequestId-java.lang.String-}
```
public final void setClientRequestId(String value)
```


Получает или задает идентификатор запроса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setConnectionGroupName(String value) {#setConnectionGroupName-java.lang.String-}
```
public final void setConnectionGroupName(String value)
```


Получает или задает имя группы соединений для запроса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public final void setCredentials(System.Net.ICredentials value)
```


Получает или задает учетные данные, используемые для аутентификации в Exchange Web Services. Установка свойства Credentials автоматически устанавливает UseDefaultCredentials в false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setKeepAlive(boolean value) {#setKeepAlive-boolean-}
```
public final void setKeepAlive(boolean value)
```


Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreAuthenticate(boolean value) {#setPreAuthenticate-boolean-}
```
public final void setPreAuthenticate(boolean value)
```


Получает или задает значение, указывающее, следует ли выполнять предварительную HTTP-аутентификацию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setReturnClientRequestId(boolean value) {#setReturnClientRequestId-boolean-}
```
public final void setReturnClientRequestId(boolean value)
```


Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setSendClientLatencies(boolean value) {#setSendClientLatencies-boolean-}
```
public final void setSendClientLatencies(boolean value)
```


Получает или задает значение, указывающее, отправляется ли информация о задержке клиента на сервер.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


Получает или задает тайм-аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. По умолчанию 100000.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUseDefaultCredentials(boolean value) {#setUseDefaultCredentials-boolean-}
```
public final void setUseDefaultCredentials(boolean value)
```


Получает или задает значение, указывающее, должны ли использоваться учетные данные пользователя, в данный момент вошедшего в Windows, для аутентификации в Exchange Web Services. Установка UseDefaultCredentials в true автоматически устанавливает свойство Credentials в null.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setUserAgent(String value) {#setUserAgent-java.lang.String-}
```
public final void setUserAgent(String value)
```


Получает или задает пользовательский агент.

Значение: Пользовательский агент.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setWebProxy(System.Net.IWebProxy value) {#setWebProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public final void setWebProxy(System.Net.IWebProxy value)
```


Получает или задает веб‑прокси, который следует использовать при отправке запросов к EWS. Установите это свойство в null, чтобы использовать прокси по умолчанию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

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

