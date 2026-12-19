---
title: "IBaseGmailClient"
second_title: "Aspose.Email for Java API Reference"
description: "Интерфейс базового класса клиента Gmail"
type: docs
weight: 774
url: /ru/java/com.aspose.email/ibasegmailclient/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public interface IBaseGmailClient extends System.IDisposable, Closeable
```

Интерфейс базового класса клиента Gmail
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [getAccessToken()](#getAccessToken--) | Получает или задаёт токен OAuth 2.0 bearer |
| [getDefaultEmail()](#getDefaultEmail--) | Получает адрес электронной почты по умолчанию |
| [getProxy()](#getProxy--) | Получает или задает прокси. |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [refreshToken()](#refreshToken--) | Обновить токен доступа |
| [setAccessToken(String value)](#setAccessToken-java.lang.String-) | Получает или задаёт токен OAuth 2.0 bearer |
| [setProxy(System.Net.IWebProxy value)](#setProxy-com.aspose.ms.System.Net.IWebProxy-) | Получает или задает прокси. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
### close() {#close--}
```
public abstract void close()
```




### getAccessToken() {#getAccessToken--}
```
public abstract String getAccessToken()
```


Получает или задаёт токен OAuth 2.0 bearer

**Returns:**
java.lang.String
### getDefaultEmail() {#getDefaultEmail--}
```
public abstract String getDefaultEmail()
```


Получает адрес электронной почты по умолчанию

**Returns:**
java.lang.String
### getProxy() {#getProxy--}
```
public abstract System.Net.IWebProxy getProxy()
```


Получает или задает прокси.

**Returns:**
com.aspose.ms.System.Net.IWebProxy
### getTimeout() {#getTimeout--}
```
public abstract int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Returns:**
int
### refreshToken() {#refreshToken--}
```
public abstract void refreshToken()
```


Обновить токен доступа

### setAccessToken(String value) {#setAccessToken-java.lang.String-}
```
public abstract void setAccessToken(String value)
```


Получает или задаёт токен OAuth 2.0 bearer

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setProxy(System.Net.IWebProxy value) {#setProxy-com.aspose.ms.System.Net.IWebProxy-}
```
public abstract void setProxy(System.Net.IWebProxy value)
```


Получает или задает прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.IWebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public abstract void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

