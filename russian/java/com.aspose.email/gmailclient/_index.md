---
title: "GmailClient"
second_title: "Aspose.Email for Java API Reference"
description: "Базовый класс для клиента Gmail"
type: docs
weight: 280
url: /ru/java/com.aspose.email/gmailclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.IBaseGmailClient](../../com.aspose.email/ibasegmailclient)
```
public abstract class GmailClient implements IBaseGmailClient
```

Базовый класс для клиента Gmail
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessToken()](#getAccessToken--) | Получает или задает токен доступа OAuth 2.0. Если установлен токен обновления, токен доступа генерируется автоматически. |
| [getClass()](#getClass--) |  |
| [getDefaultEmail()](#getDefaultEmail--) | Получает или задает адрес электронной почты по умолчанию. |
| [getDefaultTimeout()](#getDefaultTimeout--) | Получает или задает значение тайм‑аута по умолчанию для экземпляров клиента ActiveSync. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [getInstance(String accessToken, System.Net.IWebProxy proxy, String defaultEmail)](#getInstance-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-) | Получает экземпляр клиента Gmail. |
| [getInstance(String accessToken, String defaultEmail)](#getInstance-java.lang.String-java.lang.String-) | Получает экземпляр клиента Gmail. |
| [getInstance(String clientId, String clientSecret, String refreshToken, System.Net.IWebProxy proxy, String defaultEmail)](#getInstance-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-) | Получает экземпляр клиента Gmail. |
| [getInstance(String clientId, String clientSecret, String refreshToken, String defaultEmail)](#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Получает экземпляр клиента Gmail. |
| [getProxy()](#getProxy--) | Получает или задает прокси. |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [refreshToken()](#refreshToken--) | Обновить токен доступа |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | Получает или задает токен доступа OAuth 2.0. Если установлен токен обновления, токен доступа генерируется автоматически. |
| [setDefaultTimeout(int value)](#setDefaultTimeout-int-) | Получает или задает значение тайм‑аута по умолчанию для экземпляров клиента ActiveSync. Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| [setProxy(System.Net.IWebProxy value)](#setProxy-com.aspose.ms.System.Net.IWebProxy-) | Получает или задает прокси. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [toString()](#toString--) |  |
| [useJDKHTTP(boolean value)](#useJDKHTTP-boolean-) | Устанавливает значение, указывающее, используется ли JDK HTTP. |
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
### getAccessToken() {#getAccessToken--}
```
public String getAccessToken()
```


Получает или задает токен доступа OAuth 2.0. Если установлен токен обновления, токен доступа генерируется автоматически.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultEmail() {#getDefaultEmail--}
```
public String getDefaultEmail()
```


Получает или задает адрес электронной почты по умолчанию.

**Returns:**
java.lang.String
### getDefaultTimeout() {#getDefaultTimeout--}
```
public static int getDefaultTimeout()
```


Получает или задает значение тайм‑аута по умолчанию для экземпляров клиента ActiveSync. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Returns:**
int
### getInstance(String accessToken, System.Net.IWebProxy proxy, String defaultEmail) {#getInstance-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-}
```
public static IGmailClient getInstance(String accessToken, System.Net.IWebProxy proxy, String defaultEmail)
```


Получает экземпляр клиента Gmail.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| accessToken | java.lang.String | Токен доступа OAuth 2.0 |
| proxy | com.aspose.ms.System.Net.IWebProxy | IWebProxy для клиента Gmail |
| defaultEmail | java.lang.String | Адрес электронной почты по умолчанию |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getInstance(String accessToken, String defaultEmail) {#getInstance-java.lang.String-java.lang.String-}
```
public static IGmailClient getInstance(String accessToken, String defaultEmail)
```


Получает экземпляр клиента Gmail.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| accessToken | java.lang.String | Токен доступа OAuth 2.0 |
| defaultEmail | java.lang.String | Адрес электронной почты по умолчанию |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getInstance(String clientId, String clientSecret, String refreshToken, System.Net.IWebProxy proxy, String defaultEmail) {#getInstance-java.lang.String-java.lang.String-java.lang.String-com.aspose.ms.System.Net.IWebProxy-java.lang.String-}
```
public static IGmailClient getInstance(String clientId, String clientSecret, String refreshToken, System.Net.IWebProxy proxy, String defaultEmail)
```


Получает экземпляр клиента Gmail.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| clientId | java.lang.String | Идентификатор клиента, полученный из Google Cloud Console во время регистрации приложения. |
| clientSecret | java.lang.String | Секрет клиента, полученный во время регистрации приложения. |
| refreshToken | java.lang.String | OAuth 2.0 refresh token |
| proxy | com.aspose.ms.System.Net.IWebProxy | IWebProxy для клиента Gmail |
| defaultEmail | java.lang.String | Адрес электронной почты по умолчанию |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getInstance(String clientId, String clientSecret, String refreshToken, String defaultEmail) {#getInstance-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public static IGmailClient getInstance(String clientId, String clientSecret, String refreshToken, String defaultEmail)
```


Получает экземпляр клиента Gmail.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| clientId | java.lang.String | Идентификатор клиента, полученный из Google Cloud Console во время регистрации приложения. |
| clientSecret | java.lang.String | Секрет клиента, полученный во время регистрации приложения. |
| refreshToken | java.lang.String | OAuth 2.0 refresh token |
| defaultEmail | java.lang.String | Адрес электронной почты по умолчанию |

**Returns:**
[IGmailClient](../../com.aspose.email/igmailclient) - Returns instance of Gmail client
### getProxy() {#getProxy--}
```
public System.Net.IWebProxy getProxy()
```


Получает или задает прокси.

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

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




### refreshToken() {#refreshToken--}
```
public void refreshToken()
```


Обновить токен доступа

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public void setAccessToken(String value)
```


Получает или задает токен доступа OAuth 2.0. Если установлен токен обновления, токен доступа генерируется автоматически.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDefaultTimeout(int value) {#setDefaultTimeout-int-}
```
public static void setDefaultTimeout(int value)
```


Получает или задает значение тайм‑аута по умолчанию для экземпляров клиента ActiveSync. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setProxy(System.Net.IWebProxy value) {#setProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public void setProxy(System.Net.IWebProxy value)
```


Получает или задает прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### useJDKHTTP(boolean value) {#useJDKHTTP-boolean-}
```
public static void useJDKHTTP(boolean value)
```


Устанавливает значение, указывающее, используется ли JDK HTTP.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean | True, если следует использовать JDK HTTP. |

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

