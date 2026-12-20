---
title: "InboxRule.CreateRuleMoveContaining"
second_title: "Aspose.Email 的 .NET API 参考"
description: "InboxRule 方法。创建收件箱规则，将正文或主题中包含指定字符串的邮件移动到指定文件夹"
type: docs
weight: 40
url: /zh/net/aspose.email.clients.exchange/inboxrule/createrulemovecontaining/
---
## InboxRule.CreateRuleMoveContaining method

创建收件箱规则，将正文或主题中包含指定字符串的邮件移动到指定文件夹。

```csharp
public static InboxRule CreateRuleMoveContaining(string[] filter, string destinationFolderId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 过滤器 | String[] | 要搜索的字符串 |
| destinationFolderId | 字符串 | 要移动邮件的文件夹 ID |

### 返回值

已创建的 [`InboxRule`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *filter* 为 `null` 或 `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* 为 `null` 或 `empty` |

### 另请参见

* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)


