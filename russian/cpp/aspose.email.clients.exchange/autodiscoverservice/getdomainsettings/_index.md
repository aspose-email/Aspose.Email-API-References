---
title: "Метод Aspose::Email::Clients::Exchange::AutodiscoverService::GetDomainSettings"
linktitle: "GetDomainSettings"
articleTitle: "GetDomainSettings"
second_title: "Aspose.Email for C++"
description: "Извлекает указанные параметры для набора доменов."
type: docs
weight: 140
url: /ru/cpp/aspose.email.clients.exchange/autodiscoverservice/getdomainsettings/
---

## GetDomainSettings (1 of 3) {#getdomainsettings_1}

Извлекает указанные параметры для набора доменов.

**Returns:** A GetDomainSettingsResponseCollection object containing the responses for each individual domain.

```cpp
GetDomainSettings(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> domains, System::Nullable< WebService::ExchangeVersion > requestedVersion, const System::ArrayPtr< DomainSettingName > & domainSettingNames)
```

| Параметр | Описание |
| --- | --- |
| домены | SMTP-адреса доменов. |
| requestedVersion | Запрашиваемая версия службы Exchange. |
| domainSettingNames | Имена параметров домена. |

---

## GetDomainSettings (2 of 3) {#getdomainsettings_2}

Получает параметры домена, используя сервис Autodiscover SOAP.

**Returns:** GetDomainSettingsResponse collection.

```cpp
GetDomainSettings(System::SharedPtr < System::Collections::Generic::ListExt< System::String >> domains, System::SharedPtr < System::Collections::Generic::ListExt< DomainSettingName >> settings, System::Nullable< WebService::ExchangeVersion > requestedVersion)
```

| Параметр | Описание |
| --- | --- |
| домены | Домены. |
| настройки | Настройки. |
| requestedVersion | Запрашиваемая версия службы Exchange. |

---

## GetDomainSettings (3 of 3) {#getdomainsettings_3}

Получает указанные параметры для домена.

**Returns:** A DomainResponse object containing the requested settings for the specified domain.

```cpp
GetDomainSettings(System::String domain, System::Nullable< WebService::ExchangeVersion > requestedVersion, const System::ArrayPtr< DomainSettingName > & domainSettingNames)
```

| Параметр | Описание |
| --- | --- |
| домен | Домен. |
| requestedVersion | Запрашиваемая версия службы Exchange. |
| domainSettingNames | Имена параметров домена. |

