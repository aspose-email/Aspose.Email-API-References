---
title: "Aspose::Email::Mapi::MapiContact::FromVCard 方法"
linktitle: "FromVCard"
articleTitle: "FromVCard"
second_title: "Aspose.Email for C++"
description: "从包含 vCard 的指定流读取 MapiContact。"
type: docs
weight: 20
url: /zh/cpp/aspose.email.mapi/mapicontact/fromvcard/
---

## FromVCard (1 of 6) {#fromvcard_1}

从包含 vCard 的指定流读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于读取的流 |

---

## FromVCard (2 of 6) {#fromvcard_2}

从包含 vCard 的指定流读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < Aspose::Email::PersonalInfo::VCard::VCardLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于读取的流 |
| 选项 | 加载 VCardContact 时的附加选项 |

---

## FromVCard (3 of 6) {#fromvcard_3}

从包含 vCard 的指定流读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < System::Text::Encoding > encoding)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于读取的流 |
| 编码 | 流数据编码 |

---

## FromVCard (4 of 6) {#fromvcard_4}

从指定的 vCard 文件读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 用于读取的文件名 |

---

## FromVCard (5 of 6) {#fromvcard_5}

从指定的 vCard 文件读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::String filePath, System::SharedPtr < Aspose::Email::PersonalInfo::VCard::VCardLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 用于读取的文件名 |
| 选项 | 加载 VCardContact 时的附加选项 |

---

## FromVCard (6 of 6) {#fromvcard_6}

从指定的 vCard 文件读取 MapiContact。支持的 vCard 版本为 2.1 和 3.0

**Returns:** A read MapiContact

```cpp
FromVCard(System::String filePath, System::SharedPtr < System::Text::Encoding > encoding)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 用于读取的文件名 |
| 编码 | 文件数据编码 |

