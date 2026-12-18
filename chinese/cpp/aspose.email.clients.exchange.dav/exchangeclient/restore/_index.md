---
title: "Aspose::Email::Clients::Exchange::Dav::ExchangeClient::Restore method"
linktitle: "Restore"
articleTitle: "Restore"
second_title: "Aspose.Email for C++"
description: "从给定的个人存储中恢复 Exchange 文件夹。"
type: docs
weight: 400
url: /zh/cpp/aspose.email.clients.exchange.dav/exchangeclient/restore/
---

## Restore (1 of 6) {#restore_1}

从给定的个人存储中恢复 Exchange 文件夹。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < Storage::Pst::PersonalStorage > pst, Storage::Pst::RestoreOptions options)
```

| 参数 | 描述 |
| --- | --- |
| pst | 一个包含已备份 IMAP 文件夹的个人存储。 |
| 选项 | 恢复选项。 |

---

## Restore (2 of 6) {#restore_2}

从给定的个人存储中恢复指定的 Exchange 文件夹。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < Storage::Pst::PersonalStorage > pst, System::SharedPtr < ExchangeFolderInfoCollection > folders, Storage::Pst::RestoreOptions options)
```

| 参数 | 描述 |
| --- | --- |
| pst | 包含已备份 Exchange 文件夹的个人存储。 |
| 文件夹 | 要恢复的文件夹。 |
| 选项 | 恢复选项。 |

---

## Restore (3 of 6) {#restore_3}

从给定的个人存储中恢复 Exchange 文件夹。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < System::IO::Stream > stream, Storage::Pst::RestoreOptions options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 包含个人存储的流。 |
| 选项 | 恢复选项。 |

---

## Restore (4 of 6) {#restore_4}

从给定的个人存储中恢复指定的 Exchange 文件夹。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < ExchangeFolderInfoCollection > folders, Storage::Pst::RestoreOptions options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 包含个人存储的流。 |
| 文件夹 | 要恢复的文件夹。 |
| 选项 | 恢复选项。 |

---

## Restore (5 of 6) {#restore_5}

从指定的个人存储文件恢复 Exchange 文件夹。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::String fileName, Storage::Pst::RestoreOptions options)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 个人存储文件的路径。 |
| 选项 | 恢复选项。 |

---

## Restore (6 of 6) {#restore_6}

从指定的个人存储文件恢复指定的 Exchange 文件夹。

**Returns:** void Aspose::Email::Clients::Exchange::Dav::

```cpp
Restore(System::String fileName, System::SharedPtr < ExchangeFolderInfoCollection > folders, Storage::Pst::RestoreOptions options)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 个人存储文件的路径。 |
| 文件夹 | 要恢复的文件夹。 |
| 选项 | 恢复选项。 |

