---
title: "Aspose::Email::Clients::Imap::ImapQueryBuilder::HasHeader 方法"
linktitle: "HasHeader"
articleTitle: "HasHeader"
second_title: "Aspose.Email for C++"
description: "搜索具有指定字段名的标题且在标题文本（冒号后面的内容）中包含指定字符串的邮件。"
type: docs
weight: 70
url: /zh/cpp/aspose.email.clients.imap/imapquerybuilder/hasheader/
---

## HasHeader {#hasheader}

搜索具有指定字段名的标题且在标题文本（冒号后面的内容）中包含指定字符串的邮件。如果搜索字符串长度为零，则匹配所有具有指定字段名的标题行的邮件，无论其内容如何。

**Returns:** MailQuery that represents search query (one searching criteria).

```cpp
HasHeader(System::String fieldName, System::String fieldValue)
```

| 参数 | 描述 |
| --- | --- |
| fieldName | 字段的名称。 |
| fieldValue | 字段的值。 |

