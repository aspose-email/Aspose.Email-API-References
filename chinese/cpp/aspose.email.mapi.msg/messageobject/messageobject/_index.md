---
title: "Aspose::Email::Mapi::Msg::MessageObject::MessageObject constructor"
linktitle: "MessageObject"
articleTitle: "MessageObject"
second_title: "Aspose.Email for C++"
description: "初始化 MessageObject 类的新实例，内部用于嵌入式消息。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi.msg/messageobject/messageobject/
---

## MessageObject (1 of 3) {#messageobject_1}

初始化 MessageObject 类的新实例，内部用于嵌入式消息。

**Returns:** Aspose::Email::Mapi::Msg::

```cpp
MessageObject(System::SharedPtr < MessageObjectPropertiesCollection > properties, System::SharedPtr < MessageObjectRecipientsCollection > recipients, System::SharedPtr < MessageObjectAttachmentsCollection > attachments)
```

| 参数 | 描述 |
| --- | --- |
| 属性 | 属性列表。 |
| 收件人 | 收件人列表。 |
| 附件 | 附件列表。 |

---

## MessageObject (2 of 3) {#messageobject_2}

初始化 MessageObject 类的一个新实例。

**Returns:** Aspose::Email::Mapi::Msg::

```cpp
MessageObject(System::SharedPtr < System::IO::Stream > stream, MessageObjectLoadFormat loadFormat)
```

| 参数 | 描述 |
| --- | --- |
| stream | 用于初始化此对象的流。 |
| loadFormat | 源格式消息对象的存储方式。 |

---

## MessageObject (3 of 3) {#messageobject_3}

初始化 MessageObject 类的一个新实例。

**Returns:** Aspose::Email::Mapi::Msg::

```cpp
MessageObject(System::String fileName, MessageObjectLoadFormat loadFormat)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 要读取的文件名。 |
| loadFormat | 源格式消息对象的存储方式。 |

