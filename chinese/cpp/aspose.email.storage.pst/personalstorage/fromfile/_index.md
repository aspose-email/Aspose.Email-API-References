---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FromFile 方法"
linktitle: "FromFile"
articleTitle: "FromFile"
second_title: "Aspose.Email for C++"
description: "从文件加载 PST。"
type: docs
weight: 190
url: /zh/cpp/aspose.email.storage.pst/personalstorage/fromfile/
---

## FromFile (1 of 3) {#fromfile_1}

从文件加载 PST。

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromFile(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | .pst 文件的名称。 |

---

## FromFile (2 of 3) {#fromfile_2}

从文件加载 PST。

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromFile(System::String fileName, bool writable)
```

| 参数 | 描述 |
| --- | --- |
| fileName | .pst 文件的名称。 |
| 可写 | 如果设置为 true，则 pst 文件将支持写入；否则将以只读模式打开。 |

---

## FromFile (3 of 3) {#fromfile_3}

从文件加载 PST。

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromFile(System::String fileName, System::SharedPtr < PersonalStorageLoadOptions > loadOptions)
```

| 参数 | 描述 |
| --- | --- |
| fileName | .pst 文件的名称。 |
| loadOptions | 加载选项。 |

