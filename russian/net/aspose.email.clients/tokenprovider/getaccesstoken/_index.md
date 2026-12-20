---
title: "TokenProvider.GetAccessToken"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод TokenProvider. Получает токен доступа oAuth. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен у сервера"
type: docs
weight: 110
url: /ru/net/aspose.email.clients/tokenprovider/getaccesstoken/
---
## GetAccessToken() {#getaccesstoken}

Получает токен доступа oAuth. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера.

```csharp
public virtual OAuthToken GetAccessToken()
```

### Возвращаемое значение

Возвращает токен доступа oAuth

### См. также

* class [OAuthToken](../../oauthtoken/)
* class [TokenProvider](../)
* namespace [Aspose.Email.Clients](../../tokenprovider/)
* assembly [Aspose.Email](../../../)

---

## GetAccessToken(bool) {#getaccesstoken_1}

Получает токен доступа oAuth.

```csharp
public virtual OAuthToken GetAccessToken(bool ignoreExistingToken)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreExistingToken | Boolean | Если ignoreExistingToken равно true, запрашивает новый токен у сервера. В противном случае поведение зависит от того, существует токен или нет. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен у сервера. |

### Возвращаемое значение

Возвращает токен доступа oAuth

### См. также

* class [OAuthToken](../../oauthtoken/)
* class [TokenProvider](../)
* namespace [Aspose.Email.Clients](../../tokenprovider/)
* assembly [Aspose.Email](../../../)


