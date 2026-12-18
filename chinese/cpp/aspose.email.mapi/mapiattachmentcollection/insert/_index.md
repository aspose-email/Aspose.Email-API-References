---
title: "Aspose::Email::Mapi::MapiAttachmentCollection::Insert 方法"
linktitle: "插入"
articleTitle: "插入"
second_title: "Aspose.Email for C++"
description: "在指定索引处将元素插入到 T:System::Collections::ObjectModel::Collection`1 中。"
type: docs
weight: 60
url: /zh/cpp/aspose.email.mapi/mapiattachmentcollection/insert/
---

## Insert (1 of 2) {#insert_1}

在指定索引处将元素插入到 T:System::Collections::ObjectModel::Collection`1 中。

**Returns:** void Aspose::Email::Mapi::

```cpp
Insert(int32_t index, const System::SharedPtr < MapiAttachment > & item)
```

| 参数 | 描述 |
| --- | --- |
| 索引 | 应插入项目的零基索引。 |
| 项 | 要插入的对象。对于引用类型，该值可以为 null。 |

---

## Insert (2 of 2) {#insert_2}

在指定索引处将消息作为附件插入到 MapiAttachmentCollection 中。

**Returns:** void Aspose::Email::Mapi::

```cpp
Insert(int32_t index, System::String name, System::SharedPtr < MapiMessage > msg)
```

| 参数 | 描述 |
| --- | --- |
| 索引 | 应插入的基于零的索引。 |
| 名称 | 附件的名称。 |
| msg | 表示已附加消息的 MapiMessage。 |

