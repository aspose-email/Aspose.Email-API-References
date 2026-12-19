---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CheckUserAvailability метод"
linktitle: "CheckUserAvailability"
articleTitle: "CheckUserAvailability"
second_title: "Aspose.Email for C++"
description: "Проверяет доступность пользователей в указанном временном окне."
type: docs
weight: 80
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/
---

## CheckUserAvailability (1 of 2) {#checkuseravailability_1}

Проверяет доступность пользователей в указанном временном окне.

**Returns:** ExchangeUserAvailabilityCollection containing the users availability informaiton.

```cpp
CheckUserAvailability(System::SharedPtr < System::Collections::Specialized::StringCollection > users, System::SharedPtr < DateRange > timeWindow)
```

| Параметр | Описание |
| --- | --- |
| пользователи | SMTP‑адреса пользователей. |
| timeWindow | Промежуток времени для доступности запрашиваемого пользователя. |

---

## CheckUserAvailability (2 of 2) {#checkuseravailability_2}

Проверяет доступность пользователя в указанном временном окне.

**Returns:** ExchangeUserAvailability containing user availability information.

```cpp
CheckUserAvailability(System::String user, System::SharedPtr < DateRange > timeWindow)
```

| Параметр | Описание |
| --- | --- |
| пользователь | SMTP‑адрес пользователя. |
| timeWindow | Промежуток времени для доступности запрашиваемого пользователя. |

