---
title: "Aspose::Email::Clients::Graph::IGraphClient::ListMessages метод"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "Вывести MessageInfo из родительской папки."
type: docs
weight: 450
url: /ru/cpp/aspose.email.clients.graph/igraphclient/listmessages/
---

## ListMessages (1 of 2) {#listmessages_1}

Вывести MessageInfo из родительской папки.

**Returns:** Returns list of MessageInfo of the folder

```cpp
ListMessages(System::String id, System::SharedPtr < ODataQueryBuilder > queryBuilder)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор родительской папки |
| queryBuilder | Необязательный построитель OData-запросов для фильтрации сообщений. |

---

## ListMessages (2 of 2) {#listmessages_2}

Вывести MessageInfo из родительской папки.

**Returns:** Returns list of MessageInfo of the folder

```cpp
ListMessages(System::String id, System::SharedPtr < PageInfo > page, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| id | Идентификатор родительской папки |
| страница | Информация о странице |
| запрос | MailQuery, представляющий запрос поиска |

