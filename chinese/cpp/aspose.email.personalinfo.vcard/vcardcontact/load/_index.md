---
title: "Aspose::Email::PersonalInfo::VCard::VCardContact::Load 方法"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "从包含 vCard 的指定流中读取 VCardContact。"
type: docs
weight: 140
url: /zh/cpp/aspose.email.personalinfo.vcard/vcardcontact/load/
---

## Load (1 of 6) {#load_1}

从包含 vCard 的指定流中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read VCardContact

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于读取的流 |

---

## Load (2 of 6) {#load_2}

从包含 vCard 的指定流中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read VCardContact

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < System::Text::Encoding > encoding)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于读取的流 |
| 编码 | 流数据编码 |

---

## Load (3 of 6) {#load_3}

从包含 vCard 的指定流中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read VCardContact

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < VCardLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于读取的流 |
| 选项 | 加载 VCardContact 时的附加选项 |

---

## Load (4 of 6) {#load_4}

从指定的 vCard 文件中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0。

**Returns:** A read VCardContact

```cpp
Load(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 用于读取的文件名 |

---

## Load (5 of 6) {#load_5}

从指定的 vCard 文件中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0。

**Returns:** A read VCardContact

```cpp
Load(System::String filePath, System::SharedPtr < System::Text::Encoding > encoding)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 用于读取的文件名 |
| 编码 | 文件编码 |

---

## Load (6 of 6) {#load_6}

从指定的 vCard 文件中读取 VCardContact。支持的 vCard 版本为 2.1 和 3.0。

**Returns:** List of contacts

```cpp
Load(System::String filePath, System::SharedPtr < VCardLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 源文件 |
| 选项 | 加载 VCardContact 时的附加选项 |

