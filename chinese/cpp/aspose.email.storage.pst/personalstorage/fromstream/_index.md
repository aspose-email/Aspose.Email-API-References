---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FromStream 方法"
linktitle: "FromStream"
articleTitle: "FromStream"
second_title: "Aspose.Email for C++"
description: "从流加载 PST。"
type: docs
weight: 200
url: /zh/cpp/aspose.email.storage.pst/personalstorage/fromstream/
---

## FromStream (1 of 3) {#fromstream_1}

从流加载 PST。

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromStream(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 该 System.IO.Stream。 |

---

## FromStream (2 of 3) {#fromstream_2}

从流加载 PST。

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromStream(System::SharedPtr < System::IO::Stream > stream, bool writable)
```

| 参数 | 描述 |
| --- | --- |
| stream | 该 System.IO.Stream。 |
| 可写 | 如果设置为 true，则 pst 将支持写入；否则将以只读模式打开。 |

---

## FromStream (3 of 3) {#fromstream_3}

从流加载 PST。

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromStream(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < PersonalStorageLoadOptions > loadOptions)
```

| 参数 | 描述 |
| --- | --- |
| stream | 该 System.IO.Stream。 |
| loadOptions | 加载选项。 |

