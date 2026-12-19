---
title: "GraphClient"
second_title: "Aspose.Email for Java API Reference"
description: "Обеспечивает доступ к MS Exchange Server Office365 с использованием REST API."
type: docs
weight: 286
url: /ru/java/com.aspose.email/graphclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public abstract class GraphClient implements System.IDisposable, Closeable
```

Обеспечивает доступ к MS Exchange Server (Office365) с использованием REST API.
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getClient(IMultipleServicesTokenProvider tokenProvider)](#getClient-com.aspose.email.IMultipleServicesTokenProvider-) | Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient). |
| [getClient(IMultipleServicesTokenProvider tokenProvider, String tenantId)](#getClient-com.aspose.email.IMultipleServicesTokenProvider-java.lang.String-) | Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient). |
| [getClient(ITokenProvider tokenProvider)](#getClient-com.aspose.email.ITokenProvider-) | Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient). |
| [getClient(ITokenProvider tokenProvider, String tenantId)](#getClient-com.aspose.email.ITokenProvider-java.lang.String-) | Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient). |
| [getEndpoint()](#getEndpoint--) | Получает или задаёт конечную точку Microsoft Graph REST API. |
| [getMultipleServicesTokenProvider()](#getMultipleServicesTokenProvider--) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [getProxy()](#getProxy--) | Получает или задаёт данные для прокси‑доступа к серверу Exchange. |
| [getResource()](#getResource--) | Получает или задаёт тип ресурса. |
| [getResourceId()](#getResourceId--) | Получает или задаёт идентификатор ресурса. |
| [getTenantId()](#getTenantId--) | Получает или задает идентификатор арендатора |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [getTokenProvider()](#getTokenProvider--) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setEndpoint(String value)](#setEndpoint-java.lang.String-) | Получает или задаёт конечную точку Microsoft Graph REST API. |
| [setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)](#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [setProxy(System.Net.IWebProxy value)](#setProxy-com.aspose.ms.System.Net.IWebProxy-) | Получает или задаёт данные для прокси‑доступа к серверу Exchange. |
| [setResource(int value)](#setResource-int-) | Получает или задаёт тип ресурса. |
| [setResourceId(String value)](#setResourceId-java.lang.String-) | Получает или задаёт идентификатор ресурса. |
| [setTenantId(String value)](#setTenantId-java.lang.String-) | Получает или задает идентификатор арендатора |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | Получает или задаёт объект, позволяющий получить токен доступа OAuth. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### dispose() {#dispose--}
```
public void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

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
### getClient(IMultipleServicesTokenProvider tokenProvider) {#getClient-com.aspose.email.IMultipleServicesTokenProvider-}
```
public static IGraphClient getClient(IMultipleServicesTokenProvider tokenProvider)
```


Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tokenProvider | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) | Провайдер токенов позволяет получить токен доступа OAuth |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getClient(IMultipleServicesTokenProvider tokenProvider, String tenantId) {#getClient-com.aspose.email.IMultipleServicesTokenProvider-java.lang.String-}
```
public static IGraphClient getClient(IMultipleServicesTokenProvider tokenProvider, String tenantId)
```


Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tokenProvider | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) | Провайдер токенов позволяет получить токен доступа OAuth |
| tenantId | java.lang.String | Арендатор представляет собой организацию. Это выделенный экземпляр Azure AD, который получает организация или разработчик приложения, когда они создают отношения с Microsoft, например, регистрируются в Azure, Microsoft Intune или Microsoft 365. |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getClient(ITokenProvider tokenProvider) {#getClient-com.aspose.email.ITokenProvider-}
```
public static IGraphClient getClient(ITokenProvider tokenProvider)
```


Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | Провайдер токенов позволяет получить токен доступа OAuth |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getClient(ITokenProvider tokenProvider, String tenantId) {#getClient-com.aspose.email.ITokenProvider-java.lang.String-}
```
public static IGraphClient getClient(ITokenProvider tokenProvider, String tenantId)
```


Инициализирует новый экземпляр класса на основе [GraphClient](../../com.aspose.email/graphclient).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | Провайдер токенов позволяет получить токен доступа OAuth |
| tenantId | java.lang.String | Арендатор представляет собой организацию. Это выделенный экземпляр Azure AD, который получает организация или разработчик приложения, когда они создают отношения с Microsoft, например, регистрируются в Azure, Microsoft Intune или Microsoft 365. |

**Returns:**
[IGraphClient](../../com.aspose.email/igraphclient) - Returns IGraphClient object
### getEndpoint() {#getEndpoint--}
```
public String getEndpoint()
```


Получает или задает конечную точку Microsoft Graph REST API. Если не указано, значение по умолчанию — \"https://graph.microsoft.com\".

**Returns:**
java.lang.String
### getMultipleServicesTokenProvider() {#getMultipleServicesTokenProvider--}
```
public IMultipleServicesTokenProvider getMultipleServicesTokenProvider()
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Returns:**
[IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider)
### getProxy() {#getProxy--}
```
public System.Net.IWebProxy getProxy()
```


Получает или задаёт данные для прокси‑доступа к серверу Exchange.

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### getResource() {#getResource--}
```
public int getResource()
```


Получает или задаёт тип ресурса.

**Returns:**
int
### getResourceId() {#getResourceId--}
```
public String getResourceId()
```


Получает или задает идентификатор ресурса. Например, для пользователей это может быть основное имя пользователя (UPN) или идентификатор пользователя.

**Returns:**
java.lang.String
### getTenantId() {#getTenantId--}
```
public String getTenantId()
```


Получает или задает идентификатор арендатора

**Returns:**
java.lang.String
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public ITokenProvider getTokenProvider()
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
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




### setEndpoint(String value) {#setEndpoint-java.lang.String-}
```
public void setEndpoint(String value)
```


Получает или задает конечную точку Microsoft Graph REST API. Если не указано, значение по умолчанию — \"https://graph.microsoft.com\".

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value) {#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-}
```
public void setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) |  |

### setProxy(System.Net.IWebProxy value) {#setProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public void setProxy(System.Net.IWebProxy value)
```


Получает или задаёт данные для прокси‑доступа к серверу Exchange.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### setResource(int value) {#setResource-int-}
```
public void setResource(int value)
```


Получает или задаёт тип ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setResourceId(String value) {#setResourceId-java.lang.String-}
```
public void setResourceId(String value)
```


Получает или задает идентификатор ресурса. Например, для пользователей это может быть основное имя пользователя (UPN) или идентификатор пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTenantId(String value) {#setTenantId-java.lang.String-}
```
public void setTenantId(String value)
```


Получает или задает идентификатор арендатора

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public void setTokenProvider(ITokenProvider value)
```


Получает или задаёт объект, позволяющий получить токен доступа OAuth.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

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

