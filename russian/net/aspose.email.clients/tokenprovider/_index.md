---
title: "Класс TokenProvider"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.TokenProvider. Класс TokenProvider позволяет получать токен доступа для почтовых сервисов."
type: docs
weight: 16040
url: /ru/net/aspose.email.clients/tokenprovider/
---
## TokenProvider class

Класс TokenProvider позволяет получать токен доступа для почтовых сервисов.

```csharp
public class TokenProvider : ITokenProvider
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [ClientId](../../aspose.email.clients/tokenprovider/clientid/) { get; } | Идентификатор клиента, полученный при регистрации приложения. |
| virtual [ClientSecret](../../aspose.email.clients/tokenprovider/clientsecret/) { get; } | Секрет клиента, полученный при регистрации приложения. |
| virtual [ExtraParameters](../../aspose.email.clients/tokenprovider/extraparameters/) { get; } | Получает дополнительные параметры для запроса |
| virtual [Login](../../aspose.email.clients/tokenprovider/login/) { get; set; } | Получает или задает логин для базовой авторизации |
| virtual [Password](../../aspose.email.clients/tokenprovider/password/) { get; set; } | Получает или задает пароль для базовой авторизации |
| virtual [RefreshToken](../../aspose.email.clients/tokenprovider/refreshtoken/) { get; } | Токен обновления OAuth 2.0 |
| virtual [RequestUrl](../../aspose.email.clients/tokenprovider/requesturl/) { get; } | URL для получения токена доступа. |
| virtual [UseBasicAuthorization](../../aspose.email.clients/tokenprovider/usebasicauthorization/) { get; set; } | Получает или задает значение, указывающее, используется ли базовая авторизация |

## Методы

| Имя | Описание |
| --- | --- |
| static [GetInstance](../../aspose.email.clients/tokenprovider/getinstance/)(string, string, string, string) | Получает экземпляр OutlookTokenProvider для заданных параметров. |
| virtual [Dispose](../../aspose.email.clients/tokenprovider/dispose/)() | Выполняет освобождение ресурсов. |
| virtual [GetAccessToken](../../aspose.email.clients/tokenprovider/getaccesstoken/#getaccesstoken)() | Получает токен доступа oAuth. Если токен существует и его срок действия не истек, возвращает текущий токен, иначе запрашивает новый токен у сервера. |
| virtual [GetAccessToken](../../aspose.email.clients/tokenprovider/getaccesstoken/#getaccesstoken_1)(bool) | Получает токен доступа oAuth. |

## Другие члены

| Имя | Описание |
| --- | --- |
| static class [Google](../../aspose.email.clients/tokenprovider.google) | Предоставляет экземпляр TokenProvider для почтового сервера Google |
| static class [Outlook](../../aspose.email.clients/tokenprovider.outlook) | Предоставляет экземпляр TokenProvider для почтового сервера Outlook |

### См. также

* interface [ITokenProvider](../itokenprovider/)
* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


