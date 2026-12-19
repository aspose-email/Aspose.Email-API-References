---
title: "IMultipleServicesTokenProvider"
second_title: "Aspose.Email for Java API Reference"
description: "Определяет интерфейс, позволяющий получать токен доступа."
type: docs
weight: 789
url: /ru/java/com.aspose.email/imultipleservicestokenprovider/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public interface IMultipleServicesTokenProvider extends System.IDisposable
```

Определяет интерфейс, позволяющий получать токен доступа.
## Методы

| Метод | Описание |
| --- | --- |
| [getAccessToken(boolean ignoreExistingToken, String service)](#getAccessToken-boolean-java.lang.String-) | Получает токен доступа oAuth. |
| [getAccessToken(String service)](#getAccessToken-java.lang.String-) | Получает токен доступа oAuth. |
### getAccessToken(boolean ignoreExistingToken, String service) {#getAccessToken-boolean-java.lang.String-}
```
public abstract OAuthToken getAccessToken(boolean ignoreExistingToken, String service)
```


Получает токен доступа oAuth.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreExistingToken | boolean | Если ignoreExistingToken равно true, запрашивает новый токен у сервера. В противном случае поведение зависит от того, существует токен или нет. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера. |
| служба | java.lang.String | Сервисы, к которым применяется этот токен доступа. |

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
### getAccessToken(String service) {#getAccessToken-java.lang.String-}
```
public abstract OAuthToken getAccessToken(String service)
```


Получает токен доступа oAuth. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| служба | java.lang.String | Сервисы, к которым применяется этот токен доступа. |

**Returns:**
[OAuthToken](../../com.aspose.email/oauthtoken) - Returns oAuth access token
