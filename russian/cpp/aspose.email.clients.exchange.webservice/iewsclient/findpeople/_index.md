---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FindPeople метод"
linktitle: "FindPeople"
articleTitle: "FindPeople"
second_title: "Aspose.Email for C++"
description: "Находит контакты, расположенные в личном почтовом ящике указанного пользователя на сервере."
type: docs
weight: 510
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/findpeople/
---

## FindPeople (1 of 2) {#findpeople_1}

Находит контакты, расположенные в личном почтовом ящике указанного пользователя на сервере.

**Returns:** An array of Contact that represents contact information

```cpp
FindPeople(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, int32_t maxNumberOfItems)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки. |
| запрос | MailQuery, представляющий критерии поиска контактов. |
| maxNumberOfItems | Максимальное количество элементов. |

---

## FindPeople (2 of 2) {#findpeople_2}

Найти контакты, расположенные в глобальном списке адресов (GAL) на сервере.

**Returns:** An array of Contact that represents contact information

```cpp
FindPeople(System::String queryString, int32_t maxNumberOfItems)
```

| Параметр | Описание |
| --- | --- |
| queryString | Представляет критерии поиска контактов. |
| maxNumberOfItems | Максимальное количество элементов. |

