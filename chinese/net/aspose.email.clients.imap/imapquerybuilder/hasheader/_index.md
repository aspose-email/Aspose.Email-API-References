---
title: "ImapQueryBuilder.HasHeader"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapQueryBuilder 方法。搜索具有指定字段名的标题且在冒号后面的标题文本中包含指定字符串的邮件。如果搜索字符串为空长度，则匹配所有具有指定字段名的标题行的邮件，不论其内容如何。"
type: docs
weight: 80
url: /zh/net/aspose.email.clients.imap/imapquerybuilder/hasheader/
---
## ImapQueryBuilder.HasHeader method

搜索具有指定字段名的标题且标题文本（冒号后面的内容）中包含指定字符串的消息。如果搜索字符串长度为零，则匹配所有具有该字段名标题行的消息，而不考虑其内容。

```csharp
public MailQuery HasHeader(string fieldName, string fieldValue)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fieldName | 字符串 | 字段的名称。 |
| fieldValue | 字符串 | 字段的值。 |

### 返回值

[`MailQuery`](../../../aspose.email.tools.search/mailquery/) that represents search query (one searching criteria).

### 另请参见

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [ImapQueryBuilder](../)
* namespace [Aspose.Email.Clients.Imap](../../imapquerybuilder/)
* assembly [Aspose.Email](../../../)


