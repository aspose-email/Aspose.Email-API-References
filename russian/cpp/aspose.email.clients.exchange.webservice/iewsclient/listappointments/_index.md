---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListAppointments метод"
linktitle: "ListAppointments"
articleTitle: "ListAppointments"
second_title: "Aspose.Email for C++"
description: "Получает список встреч для папки календаря по умолчанию"
type: docs
weight: 940
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listappointments/
---

## ListAppointments (1 of 8) {#listappointments_1}

Получает список встреч для папки календаря по умолчанию

**Returns:** Returns array of appointments

```cpp
ListAppointments()
```

---

## ListAppointments (2 of 8) {#listappointments_2}

Получает список встреч для папки календаря по умолчанию

**Returns:** Returns array of appointments

```cpp
ListAppointments(bool recursive)
```

| Параметр | Описание |
| --- | --- |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListAppointments (3 of 8) {#listappointments_3}

Получает список встреч для папки календаря по умолчанию

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий критерии поиска встреч. |

---

## ListAppointments (4 of 8) {#listappointments_4}

Получает список встреч для папки календаря по умолчанию

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| запрос | MailQuery, представляющий критерии поиска встреч. |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListAppointments (5 of 8) {#listappointments_5}

Получает список встреч для папки календаря по умолчанию

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri)
```

| Параметр | Описание |
| --- | --- |
| extendedProperties | Расширенные свойства полученного элемента |

---

## ListAppointments (6 of 8) {#listappointments_6}

Получает список встреч для указанной папки календаря

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

---

## ListAppointments (7 of 8) {#listappointments_7}

Получает список встреч для указанной папки календаря

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| запрос | MailQuery, представляющий критерии поиска встреч. |

---

## ListAppointments (8 of 8) {#listappointments_8}

Получает список встреч для указанной папки календаря

**Returns:** Returns array of appointments

```cpp
ListAppointments(System::String folderUri, System::SharedPtr < Tools::Search::MailQuery > query, bool recursive)
```

| Параметр | Описание |
| --- | --- |
| folderUri | Папка для поиска встреч. |
| запрос | MailQuery, представляющий критерии поиска встреч. |
| рекурсивный | Указывает, требуется ли рекурсивное перечисление. |

