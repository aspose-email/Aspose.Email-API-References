---
title: "Aspose::Email::MailMessage::LoadInternal 方法"
linktitle: "LoadInternal"
articleTitle: "LoadInternal"
second_title: "Aspose.Email for C++"
description: "从流中加载消息。"
type: docs
weight: 700
url: /zh/cpp/aspose.email/mailmessage/loadinternal/
---

## LoadInternal (1 of 2) {#loadinternal_1}

从流加载消息。注意！！！如果您不需要为 Dynabic.Metered 增加客户消耗积分，请调用此方法。

**Returns:** E-mail message

```cpp
LoadInternal(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 表示 eml 或 msg 格式消息的流 |

---

## LoadInternal (2 of 2) {#loadinternal_2}

使用附加选项从流中加载消息。注意！！！如果您不需要为 Dynabic.Metered 增加客户消费额度，请调用此方法。

**Returns:** Mail message MailMessage .

```cpp
LoadInternal(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < LoadOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| stream | 源流 System::IO::Stream . |
| 选项 | 附加选项 LoadOptions 。 |

