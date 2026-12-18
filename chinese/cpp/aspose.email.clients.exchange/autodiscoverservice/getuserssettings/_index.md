---
title: "Aspose::Email::Clients::Exchange::AutodiscoverService::GetUsersSettings 方法"
linktitle: "GetUsersSettings"
articleTitle: "GetUsersSettings"
second_title: "Aspose.Email for C++"
description: "检索一组用户的指定设置。"
type: docs
weight: 180
url: /zh/cpp/aspose.email.clients.exchange/autodiscoverservice/getuserssettings/
---

## GetUsersSettings {#getuserssettings}

检索一组用户的指定设置。

**Returns:** A GetUserSettingsResponseCollection object containing the responses for each individual user.

```cpp
GetUsersSettings(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> userSmtpAddresses, const System::ArrayPtr< UserSettingName > & userSettingNames)
```

| 参数 | 描述 |
| --- | --- |
| userSmtpAddresses | 用户的 SMTP 地址。 |
| userSettingNames | 用户设置名称。 |

