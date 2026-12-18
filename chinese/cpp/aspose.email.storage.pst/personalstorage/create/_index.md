---
title: "Aspose::Email::Storage::Pst::PersonalStorage::Create 方法"
linktitle: "创建"
articleTitle: "创建"
second_title: "Aspose.Email for C++"
description: "在流中创建 PST。"
type: docs
weight: 60
url: /zh/cpp/aspose.email.storage.pst/personalstorage/create/
---

## Create (1 of 3) {#create_1}

在流中创建 PST。

**Returns:** A PersonalStorage object that represents the new PST.

```cpp
Create(System::SharedPtr < System::IO::Stream > stream, FileFormatVersion version)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于创建 PST 的流。 |
| version | PST 文件版本。 |

---

## Create (2 of 3) {#create_2}

在流中创建 PST。

**Returns:** A PersonalStorage object that represents the new PST.

```cpp
Create(System::SharedPtr < System::IO::Stream > stream, FileFormatVersion version, bool leaveStreamOpen)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于创建 PST 的流。 |
| version | PST 文件版本。 |
| leaveStreamOpen | 在释放 PersonalStorage 时保持流打开。 |

---

## Create (3 of 3) {#create_3}

使用指定的文件名创建新的 PST 文件。

**Returns:** A PersonalStorage object that represents the new PST.

```cpp
Create(System::String fileName, FileFormatVersion version)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 文件的完整名称。 |
| version | PST 文件版本。 |

