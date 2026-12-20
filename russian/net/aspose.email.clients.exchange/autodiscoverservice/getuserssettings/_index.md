---
title: "AutodiscoverService.GetUsersSettings"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод AutodiscoverService. Получает указанные настройки для набора пользователей."
type: docs
weight: 80
url: /ru/net/aspose.email.clients.exchange/autodiscoverservice/getuserssettings/
---
## AutodiscoverService.GetUsersSettings method

Получает указанные настройки для набора пользователей.

```csharp
public GetUserSettingsResponseCollection GetUsersSettings(IEnumerable<string> userSmtpAddresses, 
    params UserSettingName[] userSettingNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| userSmtpAddresses | IEnumerable`1 | SMTP-адреса пользователей. |
| userSettingNames | UserSettingName[] | Имена пользовательских настроек. |

### Возвращаемое значение

Объект GetUserSettingsResponseCollection, содержащий ответы для каждого отдельного пользователя.

### См. также

* class [GetUserSettingsResponseCollection](../../getusersettingsresponsecollection/)
* enum [UserSettingName](../../usersettingname/)
* class [AutodiscoverService](../)
* namespace [Aspose.Email.Clients.Exchange](../../autodiscoverservice/)
* assembly [Aspose.Email](../../../)


