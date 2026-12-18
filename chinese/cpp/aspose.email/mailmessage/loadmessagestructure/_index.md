---
title: "Aspose::Email::MailMessage::LoadMessageStructure 方法"
linktitle: "LoadMessageStructure"
articleTitle: "LoadMessageStructure"
second_title: "Aspose.Email for C++"
description: "加载消息结构以及搜索文本正文和 HTML 正文部分的索引。"
type: docs
weight: 710
url: /zh/cpp/aspose.email/mailmessage/loadmessagestructure/
---

## LoadMessageStructure {#loadmessagestructure}

加载消息结构以及搜索文本正文和 HTML 正文部分的索引。

**Returns:** void Aspose::Email::

```cpp
LoadMessageStructure(System::SharedPtr < Clients::Imap::Commands::BodyStructureMultiPart > bodyStructure, System::SharedPtr < Clients::Imap::Commands::BodyStructurePart > & textBodyPart, System::SharedPtr < Clients::Imap::Commands::BodyStructurePart > & htmlBodyPart)
```

| 参数 | 描述 |
| --- | --- |
| bodyStructure | 一个包含消息结构的 BodyStructureMultiPart |
| textBodyPart | 找到的文本正文的索引 |
| htmlBodyPart | 找到的 HTML 正文的索引 |

