---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader::ReadNextMessage 方法"
linktitle: "ReadNextMessage"
articleTitle: "ReadNextMessage"
second_title: "Aspose.Email for C++"
description: "从底层存储流读取下一个消息。"
type: docs
weight: 150
url: /zh/cpp/aspose.email.storage.mbox/mboxstoragereader/readnextmessage/
---

## ReadNextMessage (1 of 5) {#readnextmessage_1}

从底层存储流读取下一个消息。

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage()
```

---

## ReadNextMessage (2 of 5) {#readnextmessage_2}

从底层存储流读取下一个消息。

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage(System::SharedPtr < EmlLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| 选项 | 在从 Mbox 存储读取消息时指定 EmlLoadOptions。 |

---

## ReadNextMessage (3 of 5) {#readnextmessage_3}

在 Aspose::Email::Storage::Mbox::MboxrdStorageReader 和 Aspose::Email::Storage::Mbox::MboxoStorageReader 中实现。

**Returns:** virtual System::SharedPtr < MailMessage > Aspose::Email::Storage::Mbox::

```cpp
ReadNextMessage(System::SharedPtr < EmlLoadOptions > options, int32_t count)
```

| 参数 | 描述 |
| --- | --- |
| 选项 |  |
| 计数 |  |

---

## ReadNextMessage (4 of 5) {#readnextmessage_4}

从底层存储流读取下一个消息。

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage(System::String & fromMarker)
```

| 参数 | 描述 |
| --- | --- |
| fromMarker | 在解析 MBox 存储文件时获取 From 标记。 |

---

## ReadNextMessage (5 of 5) {#readnextmessage_5}

从底层存储流读取下一个消息。

**Returns:** A MailMessage object if it can be read or null if no more messages are available.

```cpp
ReadNextMessage(System::String & fromMarker, System::SharedPtr < EmlLoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| fromMarker | 在解析 MBox 存储文件时获取 From 标记。 |
| 选项 | 在从 Mbox 存储读取消息时指定 EmlLoadOptions。 |

