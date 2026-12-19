---
title: "метод Aspose::Email::Storage::Mbox::MboxStorageReader::SplitInto"
linktitle: "SplitInto"
articleTitle: "SplitInto"
second_title: "Aspose.Email for C++"
description: "Разделяет хранилище mbox на части меньшего размера."
type: docs
weight: 180
url: /ru/cpp/aspose.email.storage.mbox/mboxstoragereader/splitinto/
---

## SplitInto (1 of 2) {#splitinto_1}

Разделяет хранилище mbox на части меньшего размера.

**Returns:** void Aspose::Email::Storage::Mbox::

```cpp
SplitInto(int64_t chunkSize, System::String outputPath)
```

| Параметр | Описание |
| --- | --- |
| chunkSize | Приблизительный размер блока в байтах. |
| outputPath | Путь к папке, в которой будут создаваться блоки. |

---

## SplitInto (2 of 2) {#splitinto_2}

Разделяет хранилище mbox на части меньшего размера.

**Returns:** void Aspose::Email::Storage::Mbox::

```cpp
SplitInto(int64_t chunkSize, System::String outputPath, System::String partFileNamePrefix)
```

| Параметр | Описание |
| --- | --- |
| chunkSize | Приблизительный размер блока в байтах. |
| outputPath | Путь к папке, в которой будут создаваться блоки. |
| partFileNamePrefix | Префикс, который будет добавлен к имени файла каждой части pst. Исключения ArgumentException Выбрасывается, когда параметр path имеет значение null или пустой. |
| ArgumentException | Выбрасывается, когда параметр path имеет значение null или пустой. |

