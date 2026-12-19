---
title: "Aspose::Email::Storage::Pst::FolderInfo::GetPredefinedType метод"
linktitle: "GetPredefinedType"
articleTitle: "GetPredefinedType"
second_title: "Aspose.Email for C++"
description: "Получает тип предопределённой папки."
type: docs
weight: 300
url: /ru/cpp/aspose.email.storage.pst/folderinfo/getpredefinedtype/
---

## GetPredefinedType {#getpredefinedtype}

Получает тип предопределённой папки.

**Returns:** The StandardIpmFolder enum value. If the folder is not predefined, it returns StandardIpmFolder::Unspecified

```cpp
GetPredefinedType(bool getForTopLevelParent)
```

| Параметр | Описание |
| --- | --- |
| getForTopLevelParent | Если true, возвращает предопределённый тип для родительской папки верхнего уровня. Это определяет, является ли текущая папка подпапкой предопределённой папки. Если false, возвращает предопределённый тип для текущей папки. |

