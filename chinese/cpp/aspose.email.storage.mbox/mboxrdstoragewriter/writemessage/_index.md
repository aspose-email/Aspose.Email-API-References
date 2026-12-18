---
title: "Aspose::Email::Storage::Mbox::MboxrdStorageWriter::WriteMessage 方法"
linktitle: "WriteMessage"
articleTitle: "WriteMessage"
second_title: "Aspose.Email for C++"
description: "将消息写入底层存储流。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.mbox/mboxrdstoragewriter/writemessage/
---

## WriteMessage (1 of 2) {#writemessage_1}

将消息写入底层存储流。

**Returns:** The string identifier of added message.

```cpp
WriteMessage(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要写入的消息。 |

---

## WriteMessage (2 of 2) {#writemessage_2}

将消息写入底层存储流。

**Returns:** The string identifier of added message.

```cpp
WriteMessage(System::SharedPtr < MailMessage > message, System::String & fromMarker)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要写入的消息。 |
| fromMarker | 在写入 MBox 存储文件时获取 From 标记。 |

