---
title: "Aspose::Email::Storage::Pst::FolderInfo::GetSubFolder 方法"
linktitle: "GetSubFolder"
articleTitle: "GetSubFolder"
second_title: "Aspose.Email for C++"
description: "获取子文件夹。"
type: docs
weight: 310
url: /zh/cpp/aspose.email.storage.pst/folderinfo/getsubfolder/
---

## GetSubFolder (1 of 3) {#getsubfolder_1}

获取子文件夹。

**Returns:** A FolderInfo object.

```cpp
GetSubFolder(System::String name)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 子文件夹的名称。 |

---

## GetSubFolder (2 of 3) {#getsubfolder_2}

获取子文件夹。

**Returns:** A FolderInfo object.

```cpp
GetSubFolder(System::String name, bool ignoreCase)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 子文件夹的名称。 |
| ignoreCase | 指示在匹配文件夹名称时搜索应忽略大小写敏感性。 |

---

## GetSubFolder (3 of 3) {#getsubfolder_3}

从当前文件夹检索具有指定名称的子文件夹。

**Returns:** The FolderInfo representing the retrieved subfolder, or null if the subfolder is not found.

```cpp
GetSubFolder(System::String name, bool ignoreCase, bool handlePathSeparator)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 要检索的子文件夹的名称。 |
| ignoreCase | 指定是否对具有给定名称的文件夹执行不区分大小写的搜索。 |
| handlePathSeparator | 指定如果指定的文件夹名称包含反斜杠，是否应将其视为路径。 |

