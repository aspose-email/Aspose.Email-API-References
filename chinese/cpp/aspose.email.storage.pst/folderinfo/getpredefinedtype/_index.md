---
title: "Aspose::Email::Storage::Pst::FolderInfo::GetPredefinedType 方法"
linktitle: "GetPredefinedType"
articleTitle: "GetPredefinedType"
second_title: "Aspose.Email for C++"
description: "获取预定义文件夹的类型。"
type: docs
weight: 300
url: /zh/cpp/aspose.email.storage.pst/folderinfo/getpredefinedtype/
---

## GetPredefinedType {#getpredefinedtype}

获取预定义文件夹的类型。

**Returns:** The StandardIpmFolder enum value. If the folder is not predefined, it returns StandardIpmFolder::Unspecified

```cpp
GetPredefinedType(bool getForTopLevelParent)
```

| 参数 | 描述 |
| --- | --- |
| getForTopLevelParent | 如果为 true，则返回顶层父文件夹的预定义类型。这决定当前文件夹是否是预定义文件夹的子文件夹。如果为 false，则返回当前文件夹的预定义类型。 |

