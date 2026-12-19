---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListItems метод"
linktitle: "ListItems"
articleTitle: "ListItems"
second_title: "Aspose.Email for C++"
description: "Получить список URI элементов в указанной папке"
type: docs
weight: 990
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listitems/
---

## ListItems (1 of 6) {#listitems_1}

Получить список URI элементов в указанной папке

**Returns:** Returns list of item uries

```cpp
ListItems(System::String folder)
```

| Параметр | Описание |
| --- | --- |
| папка | папка для поиска элементов |

---

## ListItems (2 of 6) {#listitems_2}

Получить список URI элементов в указанной папке

**Returns:** Returns list of item uries

```cpp
ListItems(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| папка | папка для поиска элементов |
| запрос | Дополнительные условия для выбора элементов |

---

## ListItems (3 of 6) {#listitems_3}

Получить список URI элементов в указанной папке

**Returns:** Returns list of item uries

```cpp
ListItems(System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| папка | папка для поиска элементов |
| запрос | Дополнительные условия для выбора элементов |
| рекурсивный | Указывает, следует ли делать запрос рекурсивным. |

---

## ListItems (4 of 6) {#listitems_4}

Получить список URI элементов в указанной папке

**Returns:** Returns list of item uries

```cpp
ListItems(System::String mailbox, System::String folder)
```

| Параметр | Описание |
| --- | --- |
| почтовый ящик | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | папка для поиска элементов |

---

## ListItems (5 of 6) {#listitems_5}

Получить список URI элементов в указанной папке

**Returns:** Returns list of item uries

```cpp
ListItems(System::String mailbox, System::String folder, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| почтовый ящик | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | папка для поиска элементов |
| запрос | Дополнительные условия для выбора элементов |

---

## ListItems (6 of 6) {#listitems_6}

Получить список URI элементов в указанной папке

**Returns:** Returns list of item uries

```cpp
ListItems(System::String mailbox, System::String folder, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| почтовый ящик | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| папка | папка для поиска элементов |
| запрос | Дополнительные условия для выбора элементов |
| рекурсивный | Указывает, следует ли делать запрос рекурсивным. |

