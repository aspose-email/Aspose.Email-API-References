---
title: "OAuthNetworkCredential"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет NetworkCredential для OAuth-аутентификации."
type: docs
weight: 565
url: /ru/java/com.aspose.email/oauthnetworkcredential/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.Net.NetworkCredential

**All Implemented Interfaces:**
com.aspose.ms.System.Net.ICredentialsByHost
```
public class OAuthNetworkCredential extends System.Net.NetworkCredential implements System.Net.ICredentialsByHost
```

Представляет NetworkCredential для OAuth-аутентификации.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [OAuthNetworkCredential(String accessToken)](#OAuthNetworkCredential-java.lang.String-) | Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) |
| [OAuthNetworkCredential(ITokenProvider tokenProvider)](#OAuthNetworkCredential-com.aspose.email.ITokenProvider-) | Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) |
| [OAuthNetworkCredential(String userName, String accessToken)](#OAuthNetworkCredential-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) |
| [OAuthNetworkCredential(String userName, ITokenProvider tokenProvider)](#OAuthNetworkCredential-java.lang.String-com.aspose.email.ITokenProvider-) | Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential) |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | Получает токен доступа OAuth 2.0. |
| [getClass()](#getClass--) |  |
| [getCredential(System.Uri uri, String authType)](#getCredential-com.aspose.ms.System.Uri-java.lang.String-) |  |
| [getCredential(String host, int port, String authenticationType)](#getCredential-java.lang.String-int-java.lang.String-) | \{@inheritDoc\} |
| [getDomain()](#getDomain--) |  |
| [getPassword()](#getPassword--) |  |
| [getTokenProvider()](#getTokenProvider--) | Получает поставщика токенов. |
| [getUserName()](#getUserName--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDomain(String value)](#setDomain-java.lang.String-) |  |
| [setPassword(String value)](#setPassword-java.lang.String-) |  |
| [setUserName(String value)](#setUserName-java.lang.String-) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### OAuthNetworkCredential(String accessToken) {#OAuthNetworkCredential-java.lang.String-}
```
public OAuthNetworkCredential(String accessToken)
```


Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| accessToken | java.lang.String | Токен доступа |

### OAuthNetworkCredential(ITokenProvider tokenProvider) {#OAuthNetworkCredential-com.aspose.email.ITokenProvider-}
```
public OAuthNetworkCredential(ITokenProvider tokenProvider)
```


Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | Поставщик токенов |

### OAuthNetworkCredential(String userName, String accessToken) {#OAuthNetworkCredential-java.lang.String-java.lang.String-}
```
public OAuthNetworkCredential(String userName, String accessToken)
```


Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userName | java.lang.String | Имя пользователя |
| accessToken | java.lang.String | Токен доступа |

### OAuthNetworkCredential(String userName, ITokenProvider tokenProvider) {#OAuthNetworkCredential-java.lang.String-com.aspose.email.ITokenProvider-}
```
public OAuthNetworkCredential(String userName, ITokenProvider tokenProvider)
```


Инициализирует новый экземпляр класса [OAuthNetworkCredential](../../com.aspose.email/oauthnetworkcredential)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| userName | java.lang.String | Имя пользователя |
| tokenProvider | [ITokenProvider](../../com.aspose.email/itokenprovider) | Поставщик токенов |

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
### getAccessToken() {#getAccessToken--}
```
public final String getAccessToken()
```


Получает токен доступа OAuth 2.0.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCredential(System.Uri uri, String authType) {#getCredential-com.aspose.ms.System.Uri-java.lang.String-}
```
public System.Net.NetworkCredential getCredential(System.Uri uri, String authType)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| uri | com.aspose.ms.System.Uri |  |
| authType | java.lang.String |  |

**Returns:**
com.aspose.ms.System.Net.NetworkCredential
### getCredential(String host, int port, String authenticationType) {#getCredential-java.lang.String-int-java.lang.String-}
```
public final System.Net.NetworkCredential getCredential(String host, int port, String authenticationType)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.lang.String |  |
| порт | int |  |
| authenticationType | java.lang.String |  |

**Returns:**
com.aspose.ms.System.Net.NetworkCredential
### getDomain() {#getDomain--}
```
public String getDomain()
```




**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```




**Returns:**
java.lang.String
### getTokenProvider() {#getTokenProvider--}
```
public final ITokenProvider getTokenProvider()
```


Получает поставщика токенов.

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### getUserName() {#getUserName--}
```
public String getUserName()
```




**Returns:**
java.lang.String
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




### setDomain(String value) {#setDomain-java.lang.String-}
```
public void setDomain(String value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUserName(String value) {#setUserName-java.lang.String-}
```
public void setUserName(String value)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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

