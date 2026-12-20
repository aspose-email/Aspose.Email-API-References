---
title: "IAsyncTokenProvider.GetAccessTokenAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncTokenProvider. Получает токен доступа oAuth"
type: docs
weight: 10
url: /ru/net/aspose.email.clients/iasynctokenprovider/getaccesstokenasync/
---
## IAsyncTokenProvider.GetAccessTokenAsync method

Получает токен доступа oAuth.

```csharp
public Task<OAuthToken> GetAccessTokenAsync(bool ignoreExistingToken = false, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreExistingToken | Boolean | Если ignoreExistingToken равно true, запрашивает новый токен у сервера. В противном случае поведение зависит от того, существует токен или нет. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен у сервера. |
| cancellationToken | CancellationToken | Токен отмены |

### Возвращаемое значение

Возвращает токен доступа oAuth

### См. также

* class [OAuthToken](../../oauthtoken/)
* interface [IAsyncTokenProvider](../)
* namespace [Aspose.Email.Clients](../../iasynctokenprovider/)
* assembly [Aspose.Email](../../../)


