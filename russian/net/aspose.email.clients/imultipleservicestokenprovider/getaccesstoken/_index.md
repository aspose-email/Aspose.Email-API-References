---
title: "IMultipleServicesTokenProvider.GetAccessToken"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IMMultipleServicesTokenProvider. Получает токен доступа oAuth. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен у сервера."
type: docs
weight: 10
url: /ru/net/aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/
---
## GetAccessToken(string) {#getaccesstoken_1}

Получает токен доступа oAuth. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера.

```csharp
public OAuthToken GetAccessToken(string service)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| служба | String | Сервисы, к которым применяется этот токен доступа. |

### Возвращаемое значение

Возвращает токен доступа oAuth

### См. также

* class [OAuthToken](../../oauthtoken/)
* interface [IMultipleServicesTokenProvider](../)
* namespace [Aspose.Email.Clients](../../imultipleservicestokenprovider/)
* assembly [Aspose.Email](../../../)

---

## GetAccessToken(bool, string) {#getaccesstoken}

Получает токен доступа oAuth.

```csharp
public OAuthToken GetAccessToken(bool ignoreExistingToken, string service)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreExistingToken | Boolean | Если ignoreExistingToken равно true, запрашивает новый токен у сервера. В противном случае поведение зависит от того, существует токен или нет. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен у сервера. |
| служба | String | Сервисы, к которым применяется этот токен доступа. |

### Возвращаемое значение

Возвращает токен доступа oAuth

### См. также

* class [OAuthToken](../../oauthtoken/)
* interface [IMultipleServicesTokenProvider](../)
* namespace [Aspose.Email.Clients](../../imultipleservicestokenprovider/)
* assembly [Aspose.Email](../../../)


