---
title: "конструктор Aspose::Email::Clients::Imap::ImapPageInfo::ImapPageInfo"
linktitle: "ImapPageInfo"
articleTitle: "ImapPageInfo"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса ImapPageInfo"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/imappageinfo/imappageinfo/
---

## ImapPageInfo (1 of 2) {#imappageinfo_1}

Инициализирует новый экземпляр класса ImapPageInfo

**Returns:** Aspose::Email::Clients::Imap::

```cpp
ImapPageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage, System::SharedPtr < System::Collections::Generic::ListExt< int64_t >> searchedSeqNums)
```

| Параметр | Описание |
| --- | --- |
| totalCount | Общее количество элементов в представлении |
| itemsPerPage | Количество элементов на странице |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| searchedSeqNums | Коллекция найденных элементов |

---

## ImapPageInfo (2 of 2) {#imappageinfo_2}

Инициализирует новый экземпляр класса ImapPageInfo

**Returns:** Aspose::Email::Clients::Imap::

```cpp
ImapPageInfo(int32_t totalCount, int32_t itemsPerPage, int32_t offset, bool lastPage, System::SharedPtr < ImapMessageInfoCollection > items)
```

| Параметр | Описание |
| --- | --- |
| totalCount | Общее количество элементов в представлении |
| offset | смещение в представлении страницы |
| lastPage | Указывает, является ли текущая страница последней страницей в представлении |
| itemsPerPage | Количество элементов на странице |
| элементы | Коллекция объектов ImapMessageInfo |

