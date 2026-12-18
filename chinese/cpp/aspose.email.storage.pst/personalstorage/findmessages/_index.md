---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FindMessages 方法"
linktitle: "FindMessages"
articleTitle: "FindMessages"
second_title: "Aspose.Email for C++"
description: "查找当前文件夹的消息标识符。"
type: docs
weight: 170
url: /zh/cpp/aspose.email.storage.pst/personalstorage/findmessages/
---

## FindMessages {#findmessages}

查找当前文件夹中消息的标识符。当读取损坏的 pst 时，GetContents 和 EnumerateMessages 方法可能抛出异常，这可能会有用。

**Returns:** Collection of entry Ids.

```cpp
FindMessages(System::String parentEntryId)
```

| 参数 | 描述 |
| --- | --- |
| parentEntryId | 父文件夹的条目 ID。 |

