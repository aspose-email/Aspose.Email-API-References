---
title: "Aspose::Email::Clients::Exchange::AppointmentPageInfo::AppointmentPageInfo конструктор"
linktitle: "AppointmentPageInfo"
articleTitle: "AppointmentPageInfo"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса AppointmentPageInfo"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.exchange/appointmentpageinfo/appointmentpageinfo/
---

## AppointmentPageInfo (1 of 6) {#appointmentpageinfo_1}

Инициализирует новый экземпляр класса AppointmentPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
AppointmentPageInfo()
```

---

## AppointmentPageInfo (2 of 6) {#appointmentpageinfo_2}

Инициализирует новый экземпляр класса AppointmentPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
AppointmentPageInfo(int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |

---

## AppointmentPageInfo (3 of 6) {#appointmentpageinfo_3}

Инициализирует новый экземпляр класса AppointmentPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
AppointmentPageInfo(int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| offset | смещение в представлении страницы |
| itemsPerPage | Количество элементов на странице |

---

## AppointmentPageInfo (4 of 6) {#appointmentpageinfo_4}

Инициализирует новый экземпляр класса AppointmentPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
AppointmentPageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| Параметр | Описание |
| --- | --- |
| totalCount | общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |

---

## AppointmentPageInfo (5 of 6) {#appointmentpageinfo_5}

Инициализирует новый экземпляр класса AppointmentPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
AppointmentPageInfo(System::SharedPtr < Calendar::AppointmentCollection > items, int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| элементы | Коллекция объектов ExchangeMessageInfo |
| offset | смещение в представлении страницы |
| itemsPerPage | Количество элементов на странице |

---

## AppointmentPageInfo (6 of 6) {#appointmentpageinfo_6}

Инициализирует новый экземпляр класса AppointmentPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
AppointmentPageInfo(System::SharedPtr < Calendar::AppointmentCollection > items, int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| Параметр | Описание |
| --- | --- |
| элементы | Коллекция объектов ExchangeMessageInfo |
| totalCount | Общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |

