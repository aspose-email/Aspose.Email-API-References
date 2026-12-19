---
title: "Aspose::Email::Clients::Google::FreebusyQuery::FreebusyQuery конструктор"
linktitle: "FreebusyQuery"
articleTitle: "FreebusyQuery"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса FreebusyQuery."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.google/freebusyquery/freebusyquery/
---

## FreebusyQuery (1 of 7) {#freebusyquery_1}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery()
```

---

## FreebusyQuery (2 of 7) {#freebusyquery_2}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> items)
```

| Параметр | Описание |
| --- | --- |
| timeMin | Конец интервала запроса. |
| timeMax | Конец интервала запроса. |
| элементы | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

---

## FreebusyQuery (3 of 7) {#freebusyquery_3}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> items)
```

| Параметр | Описание |
| --- | --- |
| timeMin | Конец интервала запроса. |
| timeMax | Конец интервала запроса. |
| timeZone | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| элементы | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

---

## FreebusyQuery (4 of 7) {#freebusyquery_4}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, System::Nullable< int32_t > groupExpansionMax, System::Nullable< int32_t > calendarExpansionMax, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> items)
```

| Параметр | Описание |
| --- | --- |
| timeMin | Конец интервала запроса. |
| timeMax | Конец интервала запроса. |
| timeZone | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| groupExpansionMax | Максимальное количество идентификаторов календарей, которые должны быть предоставлены для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой количество участников превышает это значение. |
| calendarExpansionMax | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| элементы | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

---

## FreebusyQuery (5 of 7) {#freebusyquery_5}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, const System::ArrayPtr< System::String > & items)
```

| Параметр | Описание |
| --- | --- |
| timeMin | Конец интервала запроса. |
| timeMax | Конец интервала запроса. |
| элементы | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

---

## FreebusyQuery (6 of 7) {#freebusyquery_6}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, const System::ArrayPtr< System::String > & items)
```

| Параметр | Описание |
| --- | --- |
| timeMin | Конец интервала запроса. |
| timeMax | Конец интервала запроса. |
| timeZone | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| элементы | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

---

## FreebusyQuery (7 of 7) {#freebusyquery_7}

Инициализирует новый экземпляр класса FreebusyQuery.

**Returns:** Aspose::Email::Clients::Google::

```cpp
FreebusyQuery(System::DateTime timeMin, System::DateTime timeMax, System::String timeZone, System::Nullable< int32_t > groupExpansionMax, System::Nullable< int32_t > calendarExpansionMax, const System::ArrayPtr< System::String > & items)
```

| Параметр | Описание |
| --- | --- |
| timeMin | Конец интервала запроса. |
| timeMax | Конец интервала запроса. |
| timeZone | Часовой пояс, используемый в ответе. Необязательно. По умолчанию UTC. |
| groupExpansionMax | Максимальное количество идентификаторов календарей, которые должны быть предоставлены для одной группы. Необязательно. Ошибка будет возвращена для группы, у которой количество участников превышает это значение. |
| calendarExpansionMax | Максимальное количество календарей, для которых предоставляется информация FreeBusy. Необязательно. |
| элементы | Список календарей и/или групп для запроса. Содержит идентификаторы календаря или группы. |

