---
title: "Aspose::Email::Storage::Pst::PersonalStorage::AddAttachmentToMessage 方法"
linktitle: "AddAttachmentToMessage"
articleTitle: "AddAttachmentToMessage"
second_title: "Aspose.Email for C++"
description: "使用提供路径下的文件向指定消息添加附件。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.pst/personalstorage/addattachmenttomessage/
---

## AddAttachmentToMessage (1 of 4) {#addattachmenttomessage_1}

使用提供路径下的文件向指定消息添加附件。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::SharedPtr < MessageInfo > messageInfo, System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| messageInfo | 表示目标消息的 MessageInfo 对象。 |
| filePath | 要作为附件添加的文件的完整路径。 |

---

## AddAttachmentToMessage (2 of 4) {#addattachmenttomessage_2}

使用提供的流作为附件内容，将附件添加到指定的消息中。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::SharedPtr < MessageInfo > messageInfo, System::String name, System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| messageInfo | 表示目标消息的 MessageInfo 对象。 |
| 名称 | 要添加的附件的名称。 |
| stream | 包含附件数据的流。 |

---

## AddAttachmentToMessage (3 of 4) {#addattachmenttomessage_3}

使用位于提供路径的文件，将附件添加到由指定条目 ID 标识的消息中。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::String entryId, System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| entryId | 目标消息的条目 ID。 |
| filePath | 要作为附件添加的文件的完整路径。 |

---

## AddAttachmentToMessage (4 of 4) {#addattachmenttomessage_4}

使用提供的流，将附件添加到由指定条目 ID 标识的消息中。

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
AddAttachmentToMessage(System::String entryId, System::String name, System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| entryId | 目标消息的条目 ID。 |
| 名称 | 要添加的附件的名称。 |
| stream | 包含附件数据的流。 |

