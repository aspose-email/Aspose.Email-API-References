---
title: "Aspose::Email::Clients::Exchange::ExchangeFolderPageInfo::ExchangeFolderPageInfo конструктор"
linktitle: "ExchangeFolderPageInfo"
articleTitle: "ExchangeFolderPageInfo"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса ExchangeFolderPageInfo"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.exchange/exchangefolderpageinfo/exchangefolderpageinfo/
---

## ExchangeFolderPageInfo (1 of 6) {#exchangefolderpageinfo_1}

Инициализирует новый экземпляр класса ExchangeFolderPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeFolderPageInfo()
```

---

## ExchangeFolderPageInfo (2 of 6) {#exchangefolderpageinfo_2}

Инициализирует новый экземпляр класса ExchangeFolderPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeFolderPageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| Параметр | Описание |
| --- | --- |
| totalCount | общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeFolderPageInfo (3 of 6) {#exchangefolderpageinfo_3}

Инициализирует новый экземпляр класса ExchangeFolderPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeFolderPageInfo(int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeFolderPageInfo (4 of 6) {#exchangefolderpageinfo_4}

Инициализирует новый экземпляр класса ExchangeFolderPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeFolderPageInfo(int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| offset | смещение в представлении страницы |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeFolderPageInfo (5 of 6) {#exchangefolderpageinfo_5}

Инициализирует новый экземпляр класса ExchangeFolderPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeFolderPageInfo(System::SharedPtr < ExchangeFolderInfoCollection > items, int32_t itemsPerPage, int32_t offset)
```

| Параметр | Описание |
| --- | --- |
| элементы | Коллекция объектов ExchangeMessageInfo |
| offset | смещение в представлении страницы |
| itemsPerPage | Количество элементов на странице |

---

## ExchangeFolderPageInfo (6 of 6) {#exchangefolderpageinfo_6}

Инициализирует новый экземпляр класса ExchangeFolderPageInfo

**Returns:** Aspose::Email::Clients::Exchange::

```cpp
ExchangeFolderPageInfo(System::SharedPtr < ExchangeFolderInfoCollection > items, int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage)
```

| Параметр | Описание |
| --- | --- |
| элементы | Коллекция объектов ExchangeMessageInfo |
| totalCount | Общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |

