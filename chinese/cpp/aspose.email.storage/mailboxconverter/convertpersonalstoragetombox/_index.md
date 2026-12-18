---
title: "Aspose::Email::Storage::MailboxConverter::ConvertPersonalStorageToMbox 方法"
linktitle: "ConvertPersonalStorageToMbox"
articleTitle: "ConvertPersonalStorageToMbox"
second_title: "Aspose.Email for C++"
description: "使用给定的 MboxStorageWriter 将 PersonalStorage 转换为 mbox 格式。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage/mailboxconverter/convertpersonalstoragetombox/
---

## ConvertPersonalStorageToMbox (1 of 2) {#convertpersonalstoragetombox_1}

使用给定的 MboxStorageWriter 将 PersonalStorage 转换为 mbox 格式。

**Returns:** static void Aspose::Email::Storage::

```cpp
ConvertPersonalStorageToMbox(System::SharedPtr < Pst::PersonalStorage > personalStorage, System::SharedPtr < Mbox::MboxStorageWriter > mboxStorageWriter, MessageAcceptanceCallback acceptanceCallback)
```

| 参数 | 描述 |
| --- | --- |
| personalStorage | 个人存储。 |
| mboxStorageWriter | mbox 存储写入器。 |
| acceptanceCallback | 接受回调，可为 null。 |

---

## ConvertPersonalStorageToMbox (2 of 2) {#convertpersonalstoragetombox_2}

使用给定路径将 PersonalStorage 转换为 mbox 格式。

**Returns:** static void Aspose::Email::Storage::

```cpp
ConvertPersonalStorageToMbox(System::SharedPtr < Pst::PersonalStorage > personalStorage, System::String storagePath, MessageAcceptanceCallback acceptanceCallback)
```

| 参数 | 描述 |
| --- | --- |
| personalStorage | 个人存储。 |
| storagePath | 保存 personalStorage 结构的路径。 |
| acceptanceCallback | 接受回调，可为 null。 |

