---
title: "InboxRule.CreateRuleMoveFrom"
second_title: "Aspose.Email 的 .NET API 参考"
description: "InboxRule 方法。创建收件箱规则，将来自指定发件人的邮件移动到指定文件夹"
type: docs
weight: 50
url: /zh/net/aspose.email.clients.exchange/inboxrule/createrulemovefrom/
---
## InboxRule.CreateRuleMoveFrom method

创建收件箱规则，将来自指定发件人的邮件移动到指定文件夹。

```csharp
public static InboxRule CreateRuleMoveFrom(MailAddress from, string destinationFolderId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| from | MailAddress | 发件人的 [`EmailAddress`](../../../aspose.email.personalinfo/emailaddress/) |
| destinationFolderId | 字符串 | 要移动邮件的文件夹 ID |

### 返回值

已创建的 [`InboxRule`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *from* 为 `null` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* 为 `null` 或 `empty` |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)


