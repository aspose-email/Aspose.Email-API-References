---
title: "Aspose::Email::MailMessage::Load 方法"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "从流加载消息"
type: docs
weight: 690
url: /zh/cpp/aspose.email/mailmessage/load/
---

## Load (1 of 4) {#load_1}

从流加载消息

**Returns:** E-mail message

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 表示 eml 或 msg 格式消息的流 |

---

## Load (2 of 4) {#load_2}

使用附加选项从流加载消息。

**Returns:** Mail message MailMessage .

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < LoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 源流 System::IO::Stream . |
| 选项 | 附加选项 LoadOptions 。 |

---

## Load (3 of 4) {#load_3}

从文件加载消息

**Returns:** E-mail message

```cpp
Load(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 消息文件名。消息文件必须是 eml 或 msg 格式。 |

---

## Load (4 of 4) {#load_4}

使用附加选项从文件加载消息。

**Returns:** Mail message MailMessage .

```cpp
Load(System::String fileName, System::SharedPtr < LoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| fileName | 源文件路径 System::String . |
| 选项 | 附加选项 LoadOptions 。 |

