---
title: "Aspose::Email::Clients::Exchange::ExchangeMessagePageInfo::ExchangeMessagePageInfo конструктор"
linktitle: "ExchangeMessagePageInfo"
articleTitle: "ExchangeMessagePageInfo"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса ExchangeMessagePageInfo"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.exchange/exchangemessagepageinfo/exchangemessagepageinfo/
---

## ExchangeMessagePageInfo (1 of 6) {#exchangemessagepageinfo_1}

Инициализирует новый экземпляр класса ExchangeMessagePageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo()
```

---

## ExchangeMessagePageInfo (2 of 6) {#exchangemessagepageinfo_2}

Инициализирует новый экземпляр класса ExchangeMessagePageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeMessagePageInfo (3 of 6) {#exchangemessagepageinfo_3}

Инициализирует новый экземпляр класса ExchangeMessagePageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| offset | смещение в представлении страницы |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeMessagePageInfo (4 of 6) {#exchangemessagepageinfo_4}

Инициализирует новый экземпляр класса ExchangeMessagePageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| Параметр | Описание |
| --- | --- |
| totalCount | общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeMessagePageInfo (5 of 6) {#exchangemessagepageinfo_5}

Инициализирует новый экземпляр класса ExchangeMessagePageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(System::SharedPtr < ExchangeMessageInfoCollection > items, int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| элементы | Коллекция объектов ExchangeMessageInfo |
| offset | смещение в представлении страницы |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeMessagePageInfo (6 of 6) {#exchangemessagepageinfo_6}

Инициализирует новый экземпляр класса ExchangeMessagePageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeMessagePageInfo(System::SharedPtr < ExchangeMessageInfoCollection > items, int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| Параметр | Описание |
| --- | --- |
| элементы | Коллекция объектов ExchangeMessageInfo |
| totalCount | Общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |

