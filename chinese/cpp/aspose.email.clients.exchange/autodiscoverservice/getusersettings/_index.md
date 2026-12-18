---
title: "Aspose::Email::Clients::Exchange::AutodiscoverService::GetUserSettings 方法"
linktitle: "GetUserSettings"
articleTitle: "GetUserSettings"
second_title: "Aspose.Email for C++"
description: "使用 Autodiscover SOAP 服务获取用户设置。"
type: docs
weight: 170
url: /zh/cpp/aspose.email.clients.exchange/autodiscoverservice/getusersettings/
---

## GetUserSettings (1 of 2) {#getusersettings_1}

使用 Autodiscover SOAP 服务获取用户设置。

**Returns:** System::SharedPtr < GetUserSettingsResponseCollection > Aspose::Email::Clients::Exchange::

```cpp
GetUserSettings(System::SharedPtr < System::Collections::Generic::ListExt< System::String >> smtpAddresses, System::SharedPtr < System::Collections::Generic::ListExt< UserSettingName >> settings)
```

| 参数 | 描述 |
| --- | --- |
| smtpAddresses | 用户的 SMTP 地址。 |
| 设置 | 设置。 |

---

## GetUserSettings (2 of 2) {#getusersettings_2}

检索单个 SMTP 地址的指定设置。

**Returns:** A UserResponse object containing the requested settings for the specified user.

```cpp
GetUserSettings(System::String userSmtpAddress, const System::ArrayPtr< UserSettingName > & userSettingNames)
```

| 参数 | 描述 |
| --- | --- |
| userSmtpAddress | 用户的 SMTP 地址。 |
| userSettingNames | 用户设置名称。 |

