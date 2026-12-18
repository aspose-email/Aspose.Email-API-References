---
title: "Aspose::Email::Storage::Pst::PersonalStorage::Load 方法"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "从流加载 PST。"
type: docs
weight: 310
url: /zh/cpp/aspose.email.storage.pst/personalstorage/load/
---

## Load (1 of 2) {#load_1}

从流加载 PST。此方法在使用构造函数创建 PersonalStorage 对象时使用。

**Returns:** 'true' if the file has been loaded successfully and further traversal is possible; otherwise, false.

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 该 System.IO.Stream。 |

---

## Load (2 of 2) {#load_2}

从文件加载 PST。此方法在使用构造函数创建 PersonalStorage 对象时使用。

**Returns:** 'true' if the file has been loaded successfully and further traversal is possible; otherwise, false.

```cpp
Load(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | .pst 文件的名称。 |

