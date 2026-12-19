---
title: "TokenProvider"
second_title: "Aspose.Email for Java API Reference"
description: "Класс TokenProvider позволяет получать токен доступа для почтовых сервисов."
type: docs
weight: 713
url: /ru/java/com.aspose.email/tokenprovider/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.ITokenProvider](../../com.aspose.email/itokenprovider)
```
public class TokenProvider implements ITokenProvider
```

Класс TokenProvider позволяет получать токен доступа для почтовых сервисов.
## Методы

| Метод | Описание |
| --- | --- |
| [dispose()](#dispose--) | Выполняет освобождение ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | Получает токен доступа oAuth. |
| [getAccessToken(boolean ignoreExistingToken)](#getAccessToken-boolean-) | Получает токен доступа oAuth. |
| [getClass()](#getClass--) |  |
| [getClientId()](#getClientId--) | Идентификатор клиента, полученный при регистрации приложения. |
| [getClientSecret()](#getClientSecret--) | Секрет клиента, полученный во время регистрации приложения. |
| [getExtraParameters()](#getExtraParameters--) | Получает дополнительные параметры для запроса |
| [getInstance(String requestUrl, String clientId, String clientSecret, String refreshToken)](#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Получает экземпляр OutlookTokenProvider для заданных параметров. |
| [getLogin()](#getLogin--) | Получает или задает логин для базовой авторизации |
| [getPassword()](#getPassword--) | Получает или задает пароль для базовой авторизации |
| [getRefreshToken()](#getRefreshToken--) | OAuth 2.0 refresh token |
| [getRequestUrl()](#getRequestUrl--) | URL для получения токена доступа. |
| [getUseBasicAuthorization()](#getUseBasicAuthorization--) | Получает или задает значение, указывающее, используется ли базовая авторизация |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setLogin(String value)](#setLogin-java.lang.String-) | Получает или задает логин для базовой авторизации |
| [setPassword(String value)](#setPassword-java.lang.String-) | Получает или задает пароль для базовой авторизации |
| [setUseBasicAuthorization(boolean value)](#setUseBasicAuthorization-boolean-) | Получает или задает значение, указывающее, используется ли базовая авторизация |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### dispose() {#dispose--}
```
public void dispose()
```


Выполняет освобождение ресурсов.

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
public OAuthToken getAccessToken()
```


Получает токен доступа oAuth. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера.

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
### getAccessToken(boolean ignoreExistingToken) {#getAccessToken-boolean-}
```
public OAuthToken getAccessToken(boolean ignoreExistingToken)
```


Получает токен доступа oAuth.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreExistingToken | boolean | Если ignoreExistingToken равно true, запрашивает новый токен у сервера. В противном случае поведение зависит от того, существует токен или нет. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера. |

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getClientId() {#getClientId--}
```
public String getClientId()
```


Идентификатор клиента, полученный при регистрации приложения.

**Returns:**
java.lang.String
### getClientSecret() {#getClientSecret--}
```
public String getClientSecret()
```


Секрет клиента, полученный во время регистрации приложения.

**Returns:**
java.lang.String
### getExtraParameters() {#getExtraParameters--}
```
public System.Collections.Generic.KeyValuePair<String,String>[] getExtraParameters()
```


Получает дополнительные параметры для запроса

**Returns:**
com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.String,java.lang.String>[]
### getInstance(String requestUrl, String clientId, String clientSecret, String refreshToken) {#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public static TokenProvider getInstance(String requestUrl, String clientId, String clientSecret, String refreshToken)
```


Получает экземпляр OutlookTokenProvider для заданных параметров.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| requestUrl | java.lang.String | URL для получения токена доступа. |
| clientId | java.lang.String | Идентификатор client ID, полученный из Microsoft Account Developer Center во время регистрации приложения. |
| clientSecret | java.lang.String | Секрет клиента, полученный во время регистрации приложения. |
| refreshToken | java.lang.String | OAuth 2.0 refresh token |

**Returns:**
[TokenProvider](../../com.aspose.email/tokenprovider) - Returns an instance of the OutlookTokenProvider for defined parameters.
### getLogin() {#getLogin--}
```
public String getLogin()
```


Получает или задает логин для базовой авторизации

**Returns:**
java.lang.String
### getPassword() {#getPassword--}
```
public String getPassword()
```


Получает или задает пароль для базовой авторизации

**Returns:**
java.lang.String
### getRefreshToken() {#getRefreshToken--}
```
public String getRefreshToken()
```


OAuth 2.0 refresh token

**Returns:**
java.lang.String
### getRequestUrl() {#getRequestUrl--}
```
public String getRequestUrl()
```


URL для получения токена доступа.

**Returns:**
java.lang.String
### getUseBasicAuthorization() {#getUseBasicAuthorization--}
```
public boolean getUseBasicAuthorization()
```


Получает или задает значение, указывающее, используется ли базовая авторизация

**Returns:**
boolean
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




### setLogin(String value) {#setLogin-java.lang.String-}
```
public void setLogin(String value)
```


Получает или задает логин для базовой авторизации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public void setPassword(String value)
```


Получает или задает пароль для базовой авторизации

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseBasicAuthorization(boolean value) {#setUseBasicAuthorization-boolean-}
```
public void setUseBasicAuthorization(boolean value)
```


Получает или задает значение, указывающее, используется ли базовая авторизация

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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

