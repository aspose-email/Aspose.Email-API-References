---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader::SplitInto 方法"
linktitle: "SplitInto"
articleTitle: "SplitInto"
second_title: "Aspose.Email for C++"
description: "将 mbox 存储拆分为更小的部分。"
type: docs
weight: 180
url: /zh/cpp/aspose.email.storage.mbox/mboxstoragereader/splitinto/
---

## SplitInto (1 of 2) {#splitinto_1}

将 mbox 存储拆分为更小的部分。

**Returns:** void Aspose::Email::Storage::Mbox::

```cpp
SplitInto(int64_t chunkSize, System::String outputPath)
```

| 参数 | 描述 |
| --- | --- |
| chunkSize | 块的大致大小（字节）。 |
| outputPath | 将创建块的文件夹路径。 |

---

## SplitInto (2 of 2) {#splitinto_2}

将 mbox 存储拆分为更小的部分。

**Returns:** void Aspose::Email::Storage::Mbox::

```cpp
SplitInto(int64_t chunkSize, System::String outputPath, System::String partFileNamePrefix)
```

| 参数 | 描述 |
| --- | --- |
| chunkSize | 块的大致大小（字节）。 |
| outputPath | 将创建块的文件夹路径。 |
| partFileNamePrefix | 要添加到每个 pst 部分文件名的前缀。异常 ArgumentException 当 path 参数为 null 或空时抛出。 |
| ArgumentException | 当 path 参数为 null 或空时抛出。 |

