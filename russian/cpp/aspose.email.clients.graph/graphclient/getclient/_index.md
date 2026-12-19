---
title: "метод Aspose::Email::Clients::Graph::GraphClient::GetClient"
linktitle: "GetClient"
articleTitle: "GetClient"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса, основанного на GraphClient."
type: docs
weight: 120
url: /ru/cpp/aspose.email.clients.graph/graphclient/getclient/
---

## GetClient (1 of 2) {#getclient_1}

Инициализирует новый экземпляр класса, основанного на GraphClient.

**Returns:** Returns IGraphClient object

```cpp
GetClient(System::SharedPtr < IMultipleServicesTokenProvider > tokenProvider, System::String tenantId)
```

| Параметр | Описание |
| --- | --- |
| tokenProvider | Поставщик токенов позволяет получать OAuth токен доступа |
| tenantId | Тенант представляет собой представление организации. Это выделенный экземпляр Azure AD, который получает организация или разработчик приложения, когда организация или разработчик приложения создаёт отношение с Microsoft, например, регистрируется в Azure, Microsoft Intune или Microsoft 365. |

---

## GetClient (2 of 2) {#getclient_2}

Инициализирует новый экземпляр класса, основанного на GraphClient.

**Returns:** Returns IGraphClient object

```cpp
GetClient(System::SharedPtr < ITokenProvider > tokenProvider, System::String tenantId)
```

| Параметр | Описание |
| --- | --- |
| tokenProvider | Поставщик токенов позволяет получать OAuth токен доступа |
| tenantId | Тенант представляет собой представление организации. Это выделенный экземпляр Azure AD, который получает организация или разработчик приложения, когда организация или разработчик приложения создаёт отношение с Microsoft, например, регистрируется в Azure, Microsoft Intune или Microsoft 365. |

