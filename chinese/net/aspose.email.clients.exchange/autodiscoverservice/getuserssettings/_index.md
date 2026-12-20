---
title: "AutodiscoverService.GetUsersSettings"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AutodiscoverService 方法。检索一组用户的指定设置"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.exchange/autodiscoverservice/getuserssettings/
---
## AutodiscoverService.GetUsersSettings method

检索一组用户的指定设置。

```csharp
public GetUserSettingsResponseCollection GetUsersSettings(IEnumerable<string> userSmtpAddresses, 
    params UserSettingName[] userSettingNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userSmtpAddresses | IEnumerable`1 | 用户的 SMTP 地址。 |
| userSettingNames | UserSettingName[] | 用户设置名称。 |

### 返回值

一个 GetUserSettingsResponseCollection 对象，包含每个单独用户的响应。

### 另请参见

* class [GetUserSettingsResponseCollection](../../getusersettingsresponsecollection/)
* enum [UserSettingName](../../usersettingname/)
* class [AutodiscoverService](../)
* namespace [Aspose.Email.Clients.Exchange](../../autodiscoverservice/)
* assembly [Aspose.Email](../../../)


