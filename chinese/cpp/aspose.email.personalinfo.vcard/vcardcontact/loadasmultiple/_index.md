---
title: "Aspose::Email::PersonalInfo::VCard::VCardContact::LoadAsMultiple 方法"
linktitle: "LoadAsMultiple"
articleTitle: "LoadAsMultiple"
second_title: "Aspose.Email for C++"
description: "从多联系人流加载联系人列表。"
type: docs
weight: 150
url: /zh/cpp/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/
---

## LoadAsMultiple (1 of 6) {#loadasmultiple_1}

从多联系人流加载联系人列表。

**Returns:** List of contacs

```cpp
LoadAsMultiple(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 源流 |

---

## LoadAsMultiple (2 of 6) {#loadasmultiple_2}

从多联系人流加载联系人列表。

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < System::Text::Encoding > encoding)
```

| 参数 | 描述 |
| --- | --- |
| stream | 源流 |
| 编码 | 流数据编码，如果为 null 则使用 UTF8。 |

---

## LoadAsMultiple (3 of 6) {#loadasmultiple_3}

从多联系人流加载联系人列表。

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < VCardLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 源流 |
| 选项 | 加载 VCardContact 时的附加选项 |

---

## LoadAsMultiple (4 of 6) {#loadasmultiple_4}

从多联系人文件加载联系人列表。

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 源文件 |

---

## LoadAsMultiple (5 of 6) {#loadasmultiple_5}

从多联系人文件加载联系人列表。

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::String filePath, System::SharedPtr < System::Text::Encoding > encoding)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 源文件 |
| 编码 | 文件数据编码，如果为 null 则使用 UTF8。 |

---

## LoadAsMultiple (6 of 6) {#loadasmultiple_6}

**Returns:** List of contacts

```cpp
LoadAsMultiple(System::String filePath, System::SharedPtr < VCardLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 源文件 |
| 选项 | 加载 VCardContact 时的附加选项 |

