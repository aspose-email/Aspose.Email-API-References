---
title: "метод Aspose::Email::Storage::Pst::PersonalStorage::FindMessages"
linktitle: "FindMessages"
articleTitle: "FindMessages"
second_title: "Aspose.Email for C++"
description: "Находит идентификаторы сообщений для текущей папки."
type: docs
weight: 170
url: /ru/cpp/aspose.email.storage.pst/personalstorage/findmessages/
---

## FindMessages {#findmessages}

Находит идентификаторы сообщений для текущей папки. Это может быть полезно при чтении повреждённого pst, когда методы GetContents и EnumerateMessages могут вызвать исключение.

**Returns:** Collection of entry Ids.

```cpp
FindMessages(System::String parentEntryId)
```

| Параметр | Описание |
| --- | --- |
| parentEntryId | Идентификатор записи родительской папки. |

