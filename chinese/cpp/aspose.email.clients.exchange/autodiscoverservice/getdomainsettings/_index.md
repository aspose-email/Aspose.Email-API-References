---
title: "Aspose::Email::Clients::Exchange::AutodiscoverService::GetDomainSettings 方法"
linktitle: "GetDomainSettings"
articleTitle: "GetDomainSettings"
second_title: "Aspose.Email for C++"
description: "检索一组域的指定设置。"
type: docs
weight: 140
url: /zh/cpp/aspose.email.clients.exchange/autodiscoverservice/getdomainsettings/
---

## GetDomainSettings (1 of 3) {#getdomainsettings_1}

检索一组域的指定设置。

**Returns:** A GetDomainSettingsResponseCollection object containing the responses for each individual domain.

```cpp
GetDomainSettings(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> domains, System::Nullable< WebService::ExchangeVersion > requestedVersion, const System::ArrayPtr< DomainSettingName > & domainSettingNames)
```

| 参数 | 描述 |
| --- | --- |
| 域 | 域的 SMTP 地址。 |
| requestedVersion | Exchange 服务的请求版本。 |
| domainSettingNames | 域设置名称。 |

---

## GetDomainSettings (2 of 3) {#getdomainsettings_2}

使用 Autodiscover SOAP 服务获取域设置。

**Returns:** GetDomainSettingsResponse collection.

```cpp
GetDomainSettings(System::SharedPtr < System::Collections::Generic::ListExt< System::String >> domains, System::SharedPtr < System::Collections::Generic::ListExt< DomainSettingName >> settings, System::Nullable< WebService::ExchangeVersion > requestedVersion)
```

| 参数 | 描述 |
| --- | --- |
| 域 | 域。 |
| 设置 | 设置。 |
| requestedVersion | Exchange 服务的请求版本。 |

---

## GetDomainSettings (3 of 3) {#getdomainsettings_3}

检索域的指定设置。

**Returns:** A DomainResponse object containing the requested settings for the specified domain.

```cpp
GetDomainSettings(System::String domain, System::Nullable< WebService::ExchangeVersion > requestedVersion, const System::ArrayPtr< DomainSettingName > & domainSettingNames)
```

| 参数 | 描述 |
| --- | --- |
| 域 | 域。 |
| requestedVersion | Exchange 服务的请求版本。 |
| domainSettingNames | 域设置名称。 |

