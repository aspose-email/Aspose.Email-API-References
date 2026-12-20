---
title: "AutodiscoverService.GetUserSettings"
second_title: "Aspose.Email 的 .NET API 参考"
description: "AutodiscoverService 方法。检索单个 SMTP 地址的指定设置"
type: docs
weight: 70
url: /zh/net/aspose.email.clients.exchange/autodiscoverservice/getusersettings/
---
## AutodiscoverService.GetUserSettings method

检索单个 SMTP 地址的指定设置。

```csharp
public GetUserSettingsResponse GetUserSettings(string userSmtpAddress, 
    params UserSettingName[] userSettingNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userSmtpAddress | 字符串 | 用户的 SMTP 地址。 |
| userSettingNames | UserSettingName[] | 用户设置名称。 |

### 返回值

一个 UserResponse 对象，包含指定用户请求的设置。

## 备注

此方法将运行完整的 Autodiscover "discovery" 算法，并将遵循地址和 URL 重定向。

### 另请参见

* class [GetUserSettingsResponse](../../getusersettingsresponse/)
* enum [UserSettingName](../../usersettingname/)
* class [AutodiscoverService](../)
* namespace [Aspose.Email.Clients.Exchange](../../autodiscoverservice/)
* assembly [Aspose.Email](../../../)


