---
title: "Aspose::Email::Storage::Pst::PersonalStorage::EnumerateMessages 方法"
linktitle: "EnumerateMessages"
articleTitle: "EnumerateMessages"
second_title: "Aspose.Email for C++"
description: "公开枚举器，支持对文件夹中消息的迭代。"
type: docs
weight: 110
url: /zh/cpp/aspose.email.storage.pst/personalstorage/enumeratemessages/
---

## EnumerateMessages (1 of 2) {#enumeratemessages_1}

公开枚举器，支持对文件夹中消息的迭代。

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in folder.

```cpp
EnumerateMessages(System::String entryId)
```

| 参数 | 描述 |
| --- | --- |
| entryId | 表示父文件夹条目 ID 的字符串。 |

---

## EnumerateMessages (2 of 2) {#enumeratemessages_2}

公开枚举器，支持对文件夹中消息的迭代。

**Returns:** System::Collections::Generic::IEnumerable<T> , that represents an enumerator that iterates through a messages in folder.

```cpp
EnumerateMessages(System::String entryId, int32_t startIndex, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| entryId | 表示父文件夹条目 ID 的字符串。 |
| startIndex | 起始邮件索引。 |
| 计数 | 将检索的邮件数量。 |

