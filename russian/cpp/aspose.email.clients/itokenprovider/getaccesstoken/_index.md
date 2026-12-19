---
title: "Aspose::Email::Clients::ITokenProvider::GetAccessToken метод"
linktitle: "GetAccessToken"
articleTitle: "GetAccessToken"
second_title: "Aspose.Email for C++"
description: "Получает токен доступа oAuth."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients/itokenprovider/getaccesstoken/
---

## GetAccessToken (1 of 2) {#getaccesstoken_1}

Получает токен доступа oAuth. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен у сервера.

**Returns:** Returns oAuth access token

```cpp
GetAccessToken()
```

---

## GetAccessToken (2 of 2) {#getaccesstoken_2}

Получает токен доступа oAuth.

**Returns:** Returns oAuth access token

```cpp
GetAccessToken(bool ignoreExistingToken)
```

| Параметр | Описание |
| --- | --- |
| ignoreExistingToken | Если ignoreExistingToken равно true, запрашивает новый токен с сервера. В противном случае поведение зависит от того, существует ли токен. Если токен существует и его срок действия не истёк, возвращает текущий токен, иначе запрашивает новый токен с сервера. |

