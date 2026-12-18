---
title: "Aspose::Email::Storage::Pst::PersonalStorage::SplitInto 方法"
linktitle: "SplitInto"
articleTitle: "SplitInto"
second_title: "Aspose.Email for C++"
description: "将 pst 存储拆分为更小的部分。"
type: docs
weight: 370
url: /zh/cpp/aspose.email.storage.pst/personalstorage/splitinto/
---

## SplitInto (1 of 4) {#splitinto_1}

将 pst 存储拆分为更小的部分。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(int64_t chunkSize, System::String partFileNamePrefix, System::String path)
```

| 参数 | 描述 |
| --- | --- |
| chunkSize | 块的大致大小（字节）。 |
| path | 将创建块的文件夹路径。 |
| partFileNamePrefix | 要添加到每个 pst 部分文件名的前缀。如果提供，则前缀将添加到每个文件名的开头。如果未提供（null 或空），则 pst 部分将在没有前缀的情况下创建。 |

---

## SplitInto (2 of 4) {#splitinto_2}

将 pst 存储拆分为更小的部分。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(int64_t chunkSize, System::String path)
```

| 参数 | 描述 |
| --- | --- |
| chunkSize | 块的大致大小（字节）。 |
| path | 将创建块的文件夹路径。 |

---

## SplitInto (3 of 4) {#splitinto_3}

根据条件拆分 pst 存储。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(System::SharedPtr < System::Collections::Generic::IList< System::SharedPtr < Tools::Search::MailQuery >>> criteria, System::String partFileNamePrefix, System::String path)
```

| 参数 | 描述 |
| --- | --- |
| criteria | 表示 pst 拆分条件的 MailQuery 集合。 |
| path | 将创建块的文件夹路径。 |

---

## SplitInto (4 of 4) {#splitinto_4}

根据条件拆分 pst 存储。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
SplitInto(System::SharedPtr < System::Collections::Generic::IList< System::SharedPtr < Tools::Search::MailQuery >>> criteria, System::String path)
```

| 参数 | 描述 |
| --- | --- |
| criteria | 表示 pst 拆分条件的 MailQuery 集合。 |
| path | 将创建块的文件夹路径。 |

