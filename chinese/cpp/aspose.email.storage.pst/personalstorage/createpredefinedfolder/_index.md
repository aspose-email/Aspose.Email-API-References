---
title: "Aspose::Email::Storage::Pst::PersonalStorage::CreatePredefinedFolder 方法"
linktitle: "CreatePredefinedFolder"
articleTitle: "CreatePredefinedFolder"
second_title: "Aspose.Email for C++"
description: "创建标准的个人间消息 (IPM) 文件夹。"
type: docs
weight: 80
url: /zh/cpp/aspose.email.storage.pst/personalstorage/createpredefinedfolder/
---

## CreatePredefinedFolder (1 of 2) {#createpredefinedfolder_1}

创建标准的个人间消息 (IPM) 文件夹。

**Returns:** A FolderInfo object that represents a standard IPM folder.

```cpp
CreatePredefinedFolder(System::String name, StandardIpmFolder defaultFolder)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 文件夹的名称。 |
| defaultFolder | StandardIpmFolder 枚举的值。 |

---

## CreatePredefinedFolder (2 of 2) {#createpredefinedfolder_2}

创建标准的个人间消息 (IPM) 文件夹。

**Returns:** A FolderInfo object that represents a standard IPM folder.

```cpp
CreatePredefinedFolder(System::String name, StandardIpmFolder defaultFolder, bool createHierarchy)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 文件夹的名称。 |
| defaultFolder | StandardIpmFolder 枚举的值。 |
| createHierarchy | 如果设置为 true，则可以使用字符串表示法创建文件夹层次结构。反斜杠 ('\\') 用作路径分隔符。 |

