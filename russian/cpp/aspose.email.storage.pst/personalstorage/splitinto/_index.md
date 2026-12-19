---
title: "метод Aspose::Email::Storage::Pst::PersonalStorage::SplitInto"
linktitle: "SplitInto"
articleTitle: "SplitInto"
second_title: "Aspose.Email for C++"
description: "Разделяет хранилище pst на части меньшего размера."
type: docs
weight: 370
url: /ru/cpp/aspose.email.storage.pst/personalstorage/splitinto/
---

## SplitInto (1 of 4) {#splitinto_1}

Разделяет хранилище pst на части меньшего размера.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(int64_t chunkSize, System::String partFileNamePrefix, System::String path)
```

| Параметр | Описание |
| --- | --- |
| chunkSize | Приблизительный размер блока в байтах. |
| path | Путь к папке, в которой будут создаваться блоки. |
| partFileNamePrefix | Префикс, который будет добавлен к имени файла каждой части pst. Если указан, префикс будет добавлен в начало каждого имени файла. Если не указан (null или пустой), части pst будут созданы без префикса. |

---

## SplitInto (2 of 4) {#splitinto_2}

Разделяет хранилище pst на части меньшего размера.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(int64_t chunkSize, System::String path)
```

| Параметр | Описание |
| --- | --- |
| chunkSize | Приблизительный размер блока в байтах. |
| path | Путь к папке, в которой будут создаваться блоки. |

---

## SplitInto (3 of 4) {#splitinto_3}

Разделяет хранилище pst на основе критериев.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(System::SharedPtr < System::Collections::Generic::IList< System::SharedPtr < Tools::Search::MailQuery >>> criteria, System::String partFileNamePrefix, System::String path)
```

| Параметр | Описание |
| --- | --- |
| criteria | Коллекция MailQuery, представляющая критерии разделения pst. |
| path | Путь к папке, в которой будут создаваться блоки. |

---

## SplitInto (4 of 4) {#splitinto_4}

Разделяет хранилище pst на основе критериев.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(System::SharedPtr < System::Collections::Generic::IList< System::SharedPtr < Tools::Search::MailQuery >>> criteria, System::String path)
```

| Параметр | Описание |
| --- | --- |
| criteria | Коллекция MailQuery, представляющая критерии разделения pst. |
| path | Путь к папке, в которой будут создаваться блоки. |

