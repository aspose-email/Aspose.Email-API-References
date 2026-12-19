---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListAppointmentsByPage метод"
linktitle: "ListAppointmentsByPage"
articleTitle: "ListAppointmentsByPage"
second_title: "Aspose.Email for C++"
description: "Получает страницу с встречами для папки календаря"
type: docs
weight: 950
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/
---

## ListAppointmentsByPage (1 of 8) {#listappointmentsbypage_1}

Получает страницу с встречами для папки календаря

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |

---

## ListAppointmentsByPage (2 of 8) {#listappointmentsbypage_2}

Получает страницу с встречами для папки календаря

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(int32_t itemsPerPage, int32_t itemOffset)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |
| itemOffset | Смещение следующего элемента в представлении |

---

## ListAppointmentsByPage (3 of 8) {#listappointmentsbypage_3}

Получает страницу с встречами для папки календаря

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий критерии поиска встреч. |
| itemsPerPage | Количество элементов на странице |

---

## ListAppointmentsByPage (4 of 8) {#listappointmentsbypage_4}

Получает страницу с встречами для папки календаря

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage, int32_t itemOffset)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий критерии поиска встреч. |
| itemsPerPage | Количество элементов на странице |
| itemOffset | Смещение следующего элемента в представлении |

---

## ListAppointmentsByPage (5 of 8) {#listappointmentsbypage_5}

Получает страницу с встречами для указанной календарной папки

**Returns:** Returns collection of appointments

```cpp
ListAppointmentsByPage(System::String folderUri, int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| itemsPerPage | Количество элементов на странице |

---

## ListAppointmentsByPage (6 of 8) {#listappointmentsbypage_6}

Получает страницу с встречами для указанной календарной папки

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::String folderUri, int32_t itemsPerPage, int32_t itemOffset)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| itemsPerPage | Количество элементов на странице |
| itemOffset | Смещение следующего элемента в представлении |

---

## ListAppointmentsByPage (7 of 8) {#listappointmentsbypage_7}

Получает страницу с встречами для указанной календарной папки

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| запрос | MailQuery, представляющий критерии поиска встреч. |
| itemsPerPage | Количество элементов на странице |

---

## ListAppointmentsByPage (8 of 8) {#listappointmentsbypage_8}

Получает страницу с встречами для указанной календарной папки

**Returns:** Returns page with appointments

```cpp
ListAppointmentsByPage(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, int32_t itemsPerPage, int32_t itemOffset)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| запрос | MailQuery, представляющий критерии поиска встреч. |
| itemsPerPage | Количество элементов на странице |
| itemOffset | Смещение следующего элемента в представлении |

