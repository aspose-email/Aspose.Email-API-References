---
title: "Aspose::Email::Storage::Olm::OlmStorage::Load 方法"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "从流加载 OLM 存储。"
type: docs
weight: 110
url: /zh/cpp/aspose.email.storage.olm/olmstorage/load/
---

## Load (1 of 2) {#load_1}

从流加载 OLM 存储。当使用带有 TraversalExceptionsCallback 参数的构造函数创建 OlmStorage 对象时使用此方法。

**Returns:** 'true' if the file has been loaded successfully and further traversal is possible; otherwise, false.

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 流。 |

---

## Load (2 of 2) {#load_2}

从文件加载 OLM 存储。此方法在使用带有 TraversalExceptionsCallback 参数的构造函数创建 OlmStorage 对象时使用。

**Returns:** 'true' if the file has been loaded successfully and further traversal is possible; otherwise, false.

```cpp
Load(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 文件名。 |

