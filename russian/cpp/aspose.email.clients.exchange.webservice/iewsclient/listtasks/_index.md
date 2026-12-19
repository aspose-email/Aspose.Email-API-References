---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListTasks method"
linktitle: "ListTasks"
articleTitle: "ListTasks"
second_title: "Aspose.Email for C++"
description: "Получает списки задач Exchange для папки по умолчанию."
type: docs
weight: 1070
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listtasks/
---

## ListTasks (1 of 6) {#listtasks_1}

Получает списки задач Exchange для папки по умолчанию.

**Returns:** Tasks collection

```cpp
ListTasks()
```

---

## ListTasks (2 of 6) {#listtasks_2}

Получает списки задач Exchange.

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка задач |

---

## ListTasks (3 of 6) {#listtasks_3}

Получает списки задач Exchange.

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, int32_t maxNumberOfItems)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка задач |
| maxNumberOfItems | Максимальное количество элементов |

---

## ListTasks (4 of 6) {#listtasks_4}

Получает списки задач Exchange.

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, int32_t maxNumberOfItems, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка задач |
| maxNumberOfItems | Максимальное количество элементов |
| запрос | Запрос почты |

---

## ListTasks (5 of 6) {#listtasks_5}

Получает списки задач Exchange.

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, int32_t maxNumberOfItems, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка задач |
| maxNumberOfItems | Максимальное количество элементов |
| запрос | Запрос почты |
| рекурсивный | Получить задачи рекурсивно |

---

## ListTasks (6 of 6) {#listtasks_6}

Получает списки задач Exchange.

**Returns:** Tasks collection

```cpp
ListTasks(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| папка | Папка задач |
| запрос | Запрос почты |

