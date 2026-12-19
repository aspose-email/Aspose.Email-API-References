---
title: "AutodiscoverService"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет привязку к сервису Exchange Autodiscover."
type: docs
weight: 75
url: /ru/java/com.aspose.email/autodiscoverservice/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AutodiscoverServiceBase](../../com.aspose.email/autodiscoverservicebase)
```
public final class AutodiscoverService extends AutodiscoverServiceBase
```

Представляет привязку к сервису Exchange Autodiscover.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AutodiscoverService()](#AutodiscoverService--) | Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice). |
| [AutodiscoverService(Integer requestedServerVersion)](#AutodiscoverService-java.lang.Integer-) | Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice). |
| [AutodiscoverService(String domain)](#AutodiscoverService-java.lang.String-) | Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice). |
| [AutodiscoverService(String domain, Integer requestedServerVersion)](#AutodiscoverService-java.lang.String-java.lang.Integer-) | Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice). |
| [AutodiscoverService(URI url)](#AutodiscoverService-java.net.URI-) | Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice). |
| [AutodiscoverService(URI url, Integer requestedServerVersion)](#AutodiscoverService-java.net.URI-java.lang.Integer-) | Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice). |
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
| [getDomain()](#getDomain--) | Получает или задает домен, к которому привязана эта служба. |
| [getEnableScpLookup()](#getEnableScpLookup--) | Получает или задает значение, указывающее, должна ли AutodiscoverService выполнять поиск записей SCP (ServiceConnectionPoint) при определении URL службы Autodiscover. |
| [getHttpHeaders()](#getHttpHeaders--) | Получает коллекцию HTTP-заголовков, которые будут отправляться с каждым запросом к EWS. |
| [getHttpResponseHeaders()](#getHttpResponseHeaders--) | Получает коллекцию HTTP-заголовков из последнего ответа. |
| [getKeepAlive()](#getKeepAlive--) | Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive. |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getPreAuthenticate()](#getPreAuthenticate--) | Получает или задает значение, указывающее, следует ли выполнять предварительную HTTP-аутентификацию. |
| [getRedirectionUrlValidationCallback()](#getRedirectionUrlValidationCallback--) | Получает или задает обратный вызов проверки URL перенаправления. |
| [getRequestedServerVersion()](#getRequestedServerVersion--) | Получает запрошенную версию сервера. |
| [getReturnClientRequestId()](#getReturnClientRequestId--) | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [getSendClientLatencies()](#getSendClientLatencies--) | Получает или задает значение, указывающее, отправляется ли информация о задержке клиента на сервер. |
| [getServerInfo()](#getServerInfo--) | Получает информацию, связанную с сервером, обработавшим последний запрос. |
| [getTimeout()](#getTimeout--) | Получает или задает тайм-аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. |
| [getUrl()](#getUrl--) | Получает или задает URL, к которому привязана эта служба. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [getUseDefaultCredentials()](#getUseDefaultCredentials--) | Получает или задает значение, указывающее, должны ли использоваться учетные данные пользователя, в данный момент вошедшего в Windows, для аутентификации в Exchange Web Services. |
| [getUserAgent()](#getUserAgent--) | Получает или задает пользовательский агент. |
| [getUserSettings(String userSmtpAddress, Integer[] userSettingNames)](#getUserSettings-java.lang.String-java.lang.Integer...-) | Получает указанные настройки для одного SMTP-адреса. |
| [getUsersSettings(System.Collections.Generic.IGenericEnumerable<String> userSmtpAddresses, Integer[] userSettingNames)](#getUsersSettings-com.aspose.ms.System.Collections.Generic.IGenericEnumerable-java.lang.String--java.lang.Integer...-) | Получает указанные настройки для набора пользователей. |
| [getWebProxy()](#getWebProxy--) | Получает или задает веб‑прокси, который следует использовать при отправке запросов к EWS. |
| [hashCode()](#hashCode--) |  |
| [isExternal()](#isExternal--) | Получает значение, указывающее, является ли служба Autodiscover, на которую указывает URL, внутренней (внутри корпоративной сети) или внешней (за пределами корпоративной сети). |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAcceptGzipEncoding(boolean value)](#setAcceptGzipEncoding-boolean-) | Получает или задает значение, указывающее, следует ли принимать кодировку сжатия GZip. |
| [setClientRequestId(String value)](#setClientRequestId-java.lang.String-) | Получает или задает идентификатор запроса. |
| [setConnectionGroupName(String value)](#setConnectionGroupName-java.lang.String-) | Получает или задает имя группы соединений для запроса. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Получает или задает учетные данные, используемые для аутентификации в Exchange Web Services. |
| [setDomain(String value)](#setDomain-java.lang.String-) | Получает или задает домен, к которому привязана эта служба. |
| [setEnableScpLookup(boolean value)](#setEnableScpLookup-boolean-) | Получает или задает значение, указывающее, должна ли AutodiscoverService выполнять поиск записей SCP (ServiceConnectionPoint) при определении URL службы Autodiscover. |
| [setKeepAlive(boolean value)](#setKeepAlive-boolean-) | Получает или задает, должен ли запрос к интернет-ресурсу содержать HTTP-заголовок Connection со значением Keep-alive. |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setPreAuthenticate(boolean value)](#setPreAuthenticate-boolean-) | Получает или задает значение, указывающее, следует ли выполнять предварительную HTTP-аутентификацию. |
| [setRedirectionUrlValidationCallback(AutodiscoverRedirectionUrlValidationCallback value)](#setRedirectionUrlValidationCallback-com.aspose.email.AutodiscoverRedirectionUrlValidationCallback-) | Получает или задает обратный вызов проверки URL перенаправления. |
| [setReturnClientRequestId(boolean value)](#setReturnClientRequestId-boolean-) | Получает или задает флаг, указывающий, требуется ли клиенту, чтобы сервер возвращал идентификатор запроса. |
| [setSendClientLatencies(boolean value)](#setSendClientLatencies-boolean-) | Получает или задает значение, указывающее, отправляется ли информация о задержке клиента на сервер. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает тайм-аут, используемый при отправке HTTP‑запросов и получении HTTP‑ответов, в миллисекундах. |
| [setUrl(URI value)](#setUrl-java.net.URI-) | Получает или задает URL, к которому привязана эта служба. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [setUseDefaultCredentials(boolean value)](#setUseDefaultCredentials-boolean-) | Получает или задает значение, указывающее, должны ли использоваться учетные данные пользователя, в данный момент вошедшего в Windows, для аутентификации в Exchange Web Services. |
| [setUserAgent(String value)](#setUserAgent-java.lang.String-) | Получает или задает пользовательский агент. |
| [setWebProxy(System.Net.IWebProxy value)](#setWebProxy-com.aspose.ms.System.Net.IWebProxy-) | Получает или задает веб‑прокси, который следует использовать при отправке запросов к EWS. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AutodiscoverService() {#AutodiscoverService--}
```
public AutodiscoverService()
```


Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice).

### AutodiscoverService(Integer requestedServerVersion) {#AutodiscoverService-java.lang.Integer-}
```
public AutodiscoverService(Integer requestedServerVersion)
```


Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| requestedServerVersion | java.lang.Integer | Запрошенная версия сервера. |

### AutodiscoverService(String domain) {#AutodiscoverService-java.lang.String-}
```
public AutodiscoverService(String domain)
```


Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| домен | java.lang.String | Домен, который будет использоваться для определения URL сервиса. |

### AutodiscoverService(String domain, Integer requestedServerVersion) {#AutodiscoverService-java.lang.String-java.lang.Integer-}
```
public AutodiscoverService(String domain, Integer requestedServerVersion)
```


Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| домен | java.lang.String | Домен, который будет использоваться для определения URL сервиса. |
| requestedServerVersion | java.lang.Integer | Запрошенная версия сервера. |

### AutodiscoverService(URI url) {#AutodiscoverService-java.net.URI-}
```
public AutodiscoverService(URI url)
```


Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| url | java.net.URI | URL сервиса. |

### AutodiscoverService(URI url, Integer requestedServerVersion) {#AutodiscoverService-java.net.URI-java.lang.Integer-}
```
public AutodiscoverService(URI url, Integer requestedServerVersion)
```


Инициализирует новый экземпляр класса [AutodiscoverService](../../com.aspose.email/autodiscoverservice).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| url | java.net.URI | URL сервиса. |
| requestedServerVersion | java.lang.Integer | Запрошенная версия сервера. |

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
### getDomain() {#getDomain--}
```
public final String getDomain()
```


Получает или задает домен, к которому привязан этот сервис. Когда это свойство установлено, имя домена используется для автоматического определения URL сервиса Autodiscover.

**Returns:**
java.lang.String
### getEnableScpLookup() {#getEnableScpLookup--}
```
public final boolean getEnableScpLookup()
```


Получает или задает значение, указывающее, должна ли AutodiscoverService выполнять поиск записей SCP (ServiceConnectionPoint) при определении URL службы Autodiscover.

**Returns:**
boolean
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
### getRedirectionUrlValidationCallback() {#getRedirectionUrlValidationCallback--}
```
public final AutodiscoverRedirectionUrlValidationCallback getRedirectionUrlValidationCallback()
```


Получает или задает обратный вызов проверки URL перенаправления.

Значение: обратный вызов проверки URL перенаправления.

**Returns:**
[AutodiscoverRedirectionUrlValidationCallback](../../com.aspose.email/autodiscoverredirectionurlvalidationcallback)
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
### getUrl() {#getUrl--}
```
public final URI getUrl()
```


Получает или задает URL, к которому привязана эта служба.

**Returns:**
java.net.URI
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
### getUserSettings(String userSmtpAddress, Integer[] userSettingNames) {#getUserSettings-java.lang.String-java.lang.Integer...-}
```
public final GetUserSettingsResponse getUserSettings(String userSmtpAddress, Integer[] userSettingNames)
```


Получает указанные настройки для одного SMTP-адреса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userSmtpAddress | java.lang.String | SMTP-адреса пользователя. |
|  | userSettingNames | java.lang.Integer[] | Имена параметров пользователя. |

--------------------

Этот метод будет выполнять весь алгоритм "discovery" Autodiscover и будет следовать перенаправлениям адресов и URL. |

**Returns:**
[GetUserSettingsResponse](../../com.aspose.email/getusersettingsresponse) - A UserResponse object containing the requested settings for the specified user.
### getUsersSettings(System.Collections.Generic.IGenericEnumerable<String> userSmtpAddresses, Integer[] userSettingNames) {#getUsersSettings-com.aspose.ms.System.Collections.Generic.IGenericEnumerable-java.lang.String--java.lang.Integer...-}
```
public final GetUserSettingsResponseCollection getUsersSettings(System.Collections.Generic.IGenericEnumerable<String> userSmtpAddresses, Integer[] userSettingNames)
```


Получает указанные настройки для набора пользователей.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userSmtpAddresses | com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> | SMTP-адреса пользователей. |
| userSettingNames | java.lang.Integer[] | Имена параметров пользователя. |

**Returns:**
[GetUserSettingsResponseCollection](../../com.aspose.email/getusersettingsresponsecollection) - A GetUserSettingsResponseCollection object containing the responses for each individual user.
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
### isExternal() {#isExternal--}
```
public final Boolean isExternal()
```


Получает значение, указывающее, является ли служба Autodiscover, на которую указывает URL, внутренней (внутри корпоративной сети) или внешней (за пределами корпоративной сети).

--------------------

IsExternal равно null в следующих случаях: - Этот экземпляр был создан с именем домена и ни один метод не был вызван, - Этот экземпляр был создан с URL.

**Returns:**
java.lang.Boolean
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

### setDomain(String value) {#setDomain-java.lang.String-}
```
public final void setDomain(String value)
```


Получает или задает домен, к которому привязан этот сервис. Когда это свойство установлено, имя домена используется для автоматического определения URL сервиса Autodiscover.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setEnableScpLookup(boolean value) {#setEnableScpLookup-boolean-}
```
public final void setEnableScpLookup(boolean value)
```


Получает или задает значение, указывающее, должна ли AutodiscoverService выполнять поиск записей SCP (ServiceConnectionPoint) при определении URL службы Autodiscover.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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

### setRedirectionUrlValidationCallback(AutodiscoverRedirectionUrlValidationCallback value) {#setRedirectionUrlValidationCallback-com.aspose.email.AutodiscoverRedirectionUrlValidationCallback-}
```
public final void setRedirectionUrlValidationCallback(AutodiscoverRedirectionUrlValidationCallback value)
```


Получает или задает обратный вызов проверки URL перенаправления.

Значение: обратный вызов проверки URL перенаправления.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [AutodiscoverRedirectionUrlValidationCallback](../../com.aspose.email/autodiscoverredirectionurlvalidationcallback) |  |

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

### setUrl(URI value) {#setUrl-java.net.URI-}
```
public final void setUrl(URI value)
```


Получает или задает URL, к которому привязана эта служба.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.net.URI |  |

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

