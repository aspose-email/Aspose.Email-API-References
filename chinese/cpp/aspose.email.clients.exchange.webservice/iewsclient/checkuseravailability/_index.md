---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CheckUserAvailability 方法"
linktitle: "CheckUserAvailability"
articleTitle: "CheckUserAvailability"
second_title: "Aspose.Email for C++"
description: "检查用户在指定时间窗口内的可用性。"
type: docs
weight: 80
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/
---

## CheckUserAvailability (1 of 2) {#checkuseravailability_1}

检查用户在指定时间窗口内的可用性。

**Returns:** ExchangeUserAvailabilityCollection containing the users availability informaiton.

```cpp
CheckUserAvailability(System::SharedPtr < System::Collections::Specialized::StringCollection > users, System::SharedPtr < DateRange > timeWindow)
```

| 参数 | 描述 |
| --- | --- |
| 用户 | 用户的 SMTP 地址。 |
| timeWindow | 查询的用户可用性的时间跨度。 |

---

## CheckUserAvailability (2 of 2) {#checkuseravailability_2}

在指定的时间窗口内检查用户的可用性。

**Returns:** ExchangeUserAvailability containing user availability information.

```cpp
CheckUserAvailability(System::String user, System::SharedPtr < DateRange > timeWindow)
```

| 参数 | 描述 |
| --- | --- |
| 用户 | 用户的 SMTP 地址。 |
| timeWindow | 查询的用户可用性的时间跨度。 |

