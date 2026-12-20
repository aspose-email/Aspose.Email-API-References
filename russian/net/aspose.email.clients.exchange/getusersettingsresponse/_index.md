---
title: "Класс GetUserSettingsResponse"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Exchange.GetUserSettingsResponse класс. Представляет ответ на вызов GetUsersSettings для отдельного пользователя"
type: docs
weight: 2070
url: /ru/net/aspose.email.clients.exchange/getusersettingsresponse/
---
## GetUserSettingsResponse class

Представляет ответ на вызов GetUsersSettings для отдельного пользователя.

```csharp
public sealed class GetUserSettingsResponse : AutodiscoverResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GetUserSettingsResponse](getusersettingsresponse/)() | Инициализирует новый экземпляр класса `GetUserSettingsResponse`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ErrorCode](../../aspose.email.clients.exchange/autodiscoverresponse/errorcode/) { get; } | Получает код ошибки, возвращенный сервисом. |
| [ErrorMessage](../../aspose.email.clients.exchange/autodiscoverresponse/errormessage/) { get; } | Получает сообщение об ошибке, возвращенное сервисом. |
| [RedirectTarget](../../aspose.email.clients.exchange/getusersettingsresponse/redirecttarget/) { get; } | Получает redirectionTarget (URL или адрес электронной почты) |
| [Settings](../../aspose.email.clients.exchange/getusersettingsresponse/settings/) { get; } | Получает запрошенные настройки для пользователя. |
| [SmtpAddress](../../aspose.email.clients.exchange/getusersettingsresponse/smtpaddress/) { get; } | Получает SMTP-адрес, к которому относится этот ответ. |
| [UserSettingErrors](../../aspose.email.clients.exchange/getusersettingsresponse/usersettingerrors/) { get; } | Получает информацию об ошибке для настроек, которые не удалось вернуть. |

## Методы

| Имя | Описание |
| --- | --- |
| [TryGetSettingValue&lt;T&gt;](../../aspose.email.clients.exchange/getusersettingsresponse/trygetsettingvalue/)(UserSettingName, out T) | Пытается получить значение настройки пользователя. |

### См. также

* class [AutodiscoverResponse](../autodiscoverresponse/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


