---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ResolveContacts метод"
linktitle: "ResolveContacts"
articleTitle: "ResolveContacts"
second_title: "Aspose.Email for C++"
description: "Разрешает неоднозначные имена отображения почтовых ящиков."
type: docs
weight: 1240
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/
---

## ResolveContacts (1 of 2) {#resolvecontacts_1}

Разрешает неоднозначные отображаемые имена почтовых ящиков. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой команды Exchange.

**Returns:** An array of Contact objects.

```cpp
ResolveContacts(System::String unresolvedEntry)
```

| Параметр | Описание |
| --- | --- |
| unresolvedEntry | Имя контакта для разрешения. |

---

## ResolveContacts (2 of 2) {#resolvecontacts_2}

Разрешает неоднозначные электронные адреса и имена отображения. Примечание: максимальное количество возвращаемых контактов — 100. Это ограничение используемой операции EWS.

**Returns:** Contacts that represents contacts information

```cpp
ResolveContacts(System::String unresolvedEntry, ExchangeListContactsOptions options)
```

| Параметр | Описание |
| --- | --- |
| unresolvedEntry | Имя контакта для разрешения |
| options | Перечисляет варианты списка контактов |

