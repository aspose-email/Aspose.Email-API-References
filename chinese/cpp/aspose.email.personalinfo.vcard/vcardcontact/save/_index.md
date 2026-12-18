---
title: "Aspose::Email::PersonalInfo::VCard::VCardContact::Save 方法"
linktitle: "Save"
articleTitle: "Save"
second_title: "Aspose.Email for C++"
description: "将此 MapiContact 保存到给定的流中，使用 vCard 格式。"
type: docs
weight: 160
url: /zh/cpp/aspose.email.personalinfo.vcard/vcardcontact/save/
---

## Save (1 of 6) {#save_1}

将此 MapiContact 以 vCard 格式保存到给定的流中。支持的 vCard 版本为 2.1

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |

---

## Save (2 of 6) {#save_2}

将此 MapiContact 保存到给定的流中，使用默认选项的格式。支持的保存格式是 vCard。

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream, Mapi::ContactSaveFormat saveFormat)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |
| saveFormat | 保存格式 |

---

## Save (3 of 6) {#save_3}

将此 MapiContact 保存到给定的流中，使用指定的保存选项。支持的保存选项是 VCardSaveOptions。

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < Mapi::ContactSaveOptions > saveOptions)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于保存的流 |
| saveOptions | 保存选项 |

---

## Save (4 of 6) {#save_4}

将此 MapiContact 保存到 vCard 文件中，使用默认选项。支持的 vCard 版本是 2.1。

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | vCard 文件名 |

---

## Save (5 of 6) {#save_5}

将此 MapiContact 保存到指定的文件中，使用默认选项的格式。支持的保存格式是 vCard。

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::String filePath, Mapi::ContactSaveFormat saveFormat)
```

| 参数 | 描述 |
| --- | --- |
| filePath | vCard 文件名 |
| saveFormat | 保存格式 |

---

## Save (6 of 6) {#save_6}

将此 MapiContact 保存到文件中，使用指定的保存选项。支持的保存选项是 VCardSaveOptions。

**Returns:** void Aspose::Email::PersonalInfo::VCard::

```cpp
Save(System::String filePath, System::SharedPtr < Mapi::ContactSaveOptions > saveOptions)
```

| 参数 | 描述 |
| --- | --- |
| filePath | vCard 文件名 |
| saveOptions | 保存选项 |

