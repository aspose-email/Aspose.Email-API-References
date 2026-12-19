---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FindSubfolders метод"
linktitle: "FindSubfolders"
articleTitle: "FindSubfolders"
second_title: "Aspose.Email for C++"
description: "Находит идентификаторы подпапок для текущей папки."
type: docs
weight: 180
url: /ru/cpp/aspose.email.storage.pst/personalstorage/findsubfolders/
---

## FindSubfolders {#findsubfolders}

Находит идентификаторы подпапок для текущей папки. Это может быть полезно при чтении повреждённого pst, когда методы GetSubfolders и EnumerateFolders могут вызвать исключение.

**Returns:** Collection of entry Ids.

```cpp
FindSubfolders(System::String parentEntryId)
```

| Параметр | Описание |
| --- | --- |
| parentEntryId | Идентификатор записи родительской папки. |

