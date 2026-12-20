---
title: "AutodiscoverService.GetUserSettings"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод AutodiscoverService. Получает указанные настройки для одного SMTP-адреса."
type: docs
weight: 70
url: /ru/net/aspose.email.clients.exchange/autodiscoverservice/getusersettings/
---
## AutodiscoverService.GetUserSettings method

Получает указанные настройки для одного SMTP‑адреса.

```csharp
public GetUserSettingsResponse GetUserSettings(string userSmtpAddress, 
    params UserSettingName[] userSettingNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| userSmtpAddress | String | SMTP-адрес пользователя. |
| userSettingNames | UserSettingName[] | Имена пользовательских настроек. |

### Возвращаемое значение

Объект UserResponse, содержащий запрошенные настройки для указанного пользователя.

## Замечания

Этот метод выполнит весь алгоритм "discovery" Autodiscover и будет следовать перенаправлениям адресов и URL.

### См. также

* class [GetUserSettingsResponse](../../getusersettingsresponse/)
* enum [UserSettingName](../../usersettingname/)
* class [AutodiscoverService](../)
* namespace [Aspose.Email.Clients.Exchange](../../autodiscoverservice/)
* assembly [Aspose.Email](../../../)


