---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ResolveContacts 方法"
linktitle: "ResolveContacts"
articleTitle: "ResolveContacts"
second_title: "Aspose.Email for C++"
description: "解析模糊的邮箱显示名称。"
type: docs
weight: 1240
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/
---

## ResolveContacts (1 of 2) {#resolvecontacts_1}

解析模糊的邮箱显示名称。注意：返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。

**Returns:** An array of Contact objects.

```cpp
ResolveContacts(System::String unresolvedEntry)
```

| 参数 | 描述 |
| --- | --- |
| unresolvedEntry | 要解析的联系人名称。 |

---

## ResolveContacts (2 of 2) {#resolvecontacts_2}

解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

**Returns:** Contacts that represents contacts information

```cpp
ResolveContacts(System::String unresolvedEntry, ExchangeListContactsOptions options)
```

| 参数 | 描述 |
| --- | --- |
| unresolvedEntry | 要解析的联系人的名称 |
| 选项 | 枚举列出联系人选项 |

