---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListContacts method"
linktitle: "ListContacts"
articleTitle: "ListContacts"
second_title: "Aspose.Email for C++"
description: "Перечисляет контакты, находящиеся в указанной папке на сервере"
type: docs
weight: 960
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listcontacts/
---

## ListContacts (1 of 2) {#listcontacts_1}

Перечисляет контакты, находящиеся в указанной папке на сервере

**Returns:** An array of read MapiContact that represents contact information

```cpp
ListContacts(System::String folderUri)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки |

---

## ListContacts (2 of 2) {#listcontacts_2}

Перечисляет контакты, находящиеся в указанной папке на сервере

**Returns:** An array of read MapiContact that represents contact information

```cpp
ListContacts(System::String folderUri, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> mapiProperties)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска контактов |
| mapiProperties | Требуемые дополнительные свойства MAPI |

