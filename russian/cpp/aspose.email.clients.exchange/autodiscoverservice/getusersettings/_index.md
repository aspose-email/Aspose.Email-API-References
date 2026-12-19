---
title: "Aspose::Email::Clients::Exchange::AutodiscoverService::GetUserSettings метод"
linktitle: "GetUserSettings"
articleTitle: "GetUserSettings"
second_title: "Aspose.Email for C++"
description: "Получает пользовательские настройки с помощью службы Autodiscover SOAP."
type: docs
weight: 170
url: /ru/cpp/aspose.email.clients.exchange/autodiscoverservice/getusersettings/
---

## GetUserSettings (1 of 2) {#getusersettings_1}

Получает пользовательские настройки с помощью службы Autodiscover SOAP.

**Returns:** System::SharedPtr < GetUserSettingsResponseCollection > Aspose::Email::Clients::Exchange::

```cpp
GetUserSettings(System::SharedPtr < System::Collections::Generic::ListExt< System::String >> smtpAddresses, System::SharedPtr < System::Collections::Generic::ListExt< UserSettingName >> settings)
```

| Параметр | Описание |
| --- | --- |
| smtpAddresses | SMTP-адреса пользователей. |
| настройки | Настройки. |

---

## GetUserSettings (2 of 2) {#getusersettings_2}

Получает указанные параметры для одного SMTP-адреса.

**Returns:** A UserResponse object containing the requested settings for the specified user.

```cpp
GetUserSettings(System::String userSmtpAddress, const System::ArrayPtr< UserSettingName > & userSettingNames)
```

| Параметр | Описание |
| --- | --- |
| userSmtpAddress | SMTP-адрес пользователя. |
| userSettingNames | Имена параметров пользователя. |

