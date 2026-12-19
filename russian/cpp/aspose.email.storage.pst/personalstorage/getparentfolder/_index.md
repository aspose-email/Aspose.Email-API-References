---
title: "Aspose::Email::Storage::Pst::PersonalStorage::GetParentFolder метод"
linktitle: "GetParentFolder"
articleTitle: "GetParentFolder"
second_title: "Aspose.Email for C++"
description: "Получает родительскую папку сообщения."
type: docs
weight: 280
url: /ru/cpp/aspose.email.storage.pst/personalstorage/getparentfolder/
---

## GetParentFolder (1 of 2) {#getparentfolder_1}

Получает родительскую папку сообщения.

**Returns:** The parent folder FolderInfo of message.

```cpp
GetParentFolder(System::ArrayPtr< uint8_t > entryId)
```

| Параметр | Описание |
| --- | --- |
| entryId | Идентификатор записи сообщения или папки. |

---

## GetParentFolder (2 of 2) {#getparentfolder_2}

Находит и перечисляет все мягко удалённые элементы.

**Returns:** An enumerable collection of RestoredItemEntry objects, each containing a soft-deleted message and the folder Id it was originally located in.

```cpp
GetParentFolder(System::String entryIdString)
```

| Параметр | Описание |
| --- | --- |
| entryIdString | Строковое представление идентификатора записи сообщения или папки. |

