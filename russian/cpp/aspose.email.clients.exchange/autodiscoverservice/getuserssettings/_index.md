---
title: "Aspose::Email::Clients::Exchange::AutodiscoverService::GetUsersSettings метод"
linktitle: "GetUsersSettings"
articleTitle: "GetUsersSettings"
second_title: "Aspose.Email for C++"
description: "Извлекает указанные параметры для набора пользователей."
type: docs
weight: 180
url: /ru/cpp/aspose.email.clients.exchange/autodiscoverservice/getuserssettings/
---

## GetUsersSettings {#getuserssettings}

Извлекает указанные параметры для набора пользователей.

**Returns:** A GetUserSettingsResponseCollection object containing the responses for each individual user.

```cpp
GetUsersSettings(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> userSmtpAddresses, const System::ArrayPtr< UserSettingName > & userSettingNames)
```

| Параметр | Описание |
| --- | --- |
| userSmtpAddresses | SMTP-адреса пользователей. |
| userSettingNames | Имена параметров пользователя. |

