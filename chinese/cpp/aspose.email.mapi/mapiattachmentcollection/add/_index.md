---
title: "Aspose::Email::Mapi::MapiAttachmentCollection::Add 方法"
linktitle: "添加"
articleTitle: "添加"
second_title: "Aspose.Email for C++"
description: "将对象添加到 T:System::Collections::ObjectModel::Collection`1 的末尾。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapiattachmentcollection/add/
---

## Add (1 of 5) {#add_1}

将对象添加到 T:System::Collections::ObjectModel::Collection`1 的末尾。

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(const System::SharedPtr < MapiAttachment > & item)
```

| 参数 | 描述 |
| --- | --- |
| 项 | 要添加到 T:System::Collections::ObjectModel::Collection`1 末尾的对象。对于引用类型，该值可以为 null。 |

---

## Add (2 of 5) {#add_2}

添加新的附件。

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::ArrayPtr< uint8_t > data)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 附件的名称。 |
| 数据 | 附件数据。 |

---

## Add (3 of 5) {#add_3}

将新附件添加为嵌入式消息。

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::SharedPtr < MapiMessage > msg)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 附件的名称。 |
| msg | 表示已附加消息的 MapiMessage。 |

---

## Add (4 of 5) {#add_4}

使用指定的名称和配置选项将引用附件添加到集合中。

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::SharedPtr < ReferenceAttachmentOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 在消息中显示的附件名称。 |
| 选项 | ReferenceAttachmentOptions 的实例，包含引用附件的配置细节，例如 shared link、URL 和 provider name。 |

---

## Add (5 of 5) {#add_5}

添加引用附件。

**Returns:** void Aspose::Email::Mapi::

```cpp
Add(System::String name, System::String sharedLink, System::String url, System::String providerName)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 附件的名称。 |
| sharedLink | 由处理附件的 Web 服务提供的完整限定共享链接。 |
| url | 文件位置。 |
| providerName | 引用附件提供者的名称。 |

