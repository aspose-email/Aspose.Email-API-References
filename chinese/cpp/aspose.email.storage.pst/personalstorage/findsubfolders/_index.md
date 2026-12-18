---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FindSubfolders 方法"
linktitle: "FindSubfolders"
articleTitle: "FindSubfolders"
second_title: "Aspose.Email for C++"
description: "查找当前文件夹的子文件夹标识符。"
type: docs
weight: 180
url: /zh/cpp/aspose.email.storage.pst/personalstorage/findsubfolders/
---

## FindSubfolders {#findsubfolders}

查找当前文件夹中子文件夹的标识符。当读取损坏的 pst 时，GetSubfolders 和 EnumerateFolders 方法可能抛出异常，这可能会有用。

**Returns:** Collection of entry Ids.

```cpp
FindSubfolders(System::String parentEntryId)
```

| 参数 | 描述 |
| --- | --- |
| parentEntryId | 父文件夹的条目 ID。 |

