---
title: "Aspose::Email::Mapi::MapiMessage::FromMailMessage 方法"
linktitle: "FromMailMessage"
articleTitle: "FromMailMessage"
second_title: "Aspose.Email for C++"
description: "从 MailMessage 创建 MapiMessage 的实例。"
type: docs
weight: 100
url: /zh/cpp/aspose.email.mapi/mapimessage/frommailmessage/
---

## FromMailMessage (1 of 4) {#frommailmessage_1}

从 MailMessage 创建 MapiMessage 的实例。

**Returns:** Returns a MapiMessage instance which is loaded from the MailMessage .

```cpp
FromMailMessage(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 该 MailMessage。 |

---

## FromMailMessage (2 of 4) {#frommailmessage_2}

从 MailMessage 创建 MapiMessage 的实例。

**Returns:** MapiMessage that represents Outlook message.

```cpp
FromMailMessage(System::SharedPtr < MailMessage > message, System::SharedPtr < MapiConversionOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 该 MailMessage。 |
| 选项 | MapiFromMailMessageOptions MapiConversionOptions |

---

## FromMailMessage (3 of 4) {#frommailmessage_3}

从 EML 格式数据流创建 MapiMessage 的实例。

**Returns:** Returns a MapiMessage instance which is loaded from the EML format data stream.

```cpp
FromMailMessage(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 表示 EML 文件的数据流。 |

---

## FromMailMessage (4 of 4) {#frommailmessage_4}

从 MailMessage 创建 MapiMessage 的实例。

**Returns:** Returns a MapiMessage instance which is loaded from the MailMessage .

```cpp
FromMailMessage(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | MailMessage 的文件名。 |

