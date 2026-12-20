---
title: "InboxRule.CreateRuleDeleteFrom"
second_title: "Aspose.Email 的 .NET API 参考"
description: "InboxRule 方法。创建一个收件箱规则，删除来自指定发件人的邮件"
type: docs
weight: 30
url: /zh/net/aspose.email.clients.exchange/inboxrule/createruledeletefrom/
---
## InboxRule.CreateRuleDeleteFrom method

创建收件箱规则，删除来自指定发件人的邮件。

```csharp
public static InboxRule CreateRuleDeleteFrom(MailAddress from)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| from | MailAddress | 发件人的 [`EmailAddress`](../../../aspose.email.personalinfo/emailaddress/) |

### 返回值

已创建的 [`InboxRule`](../)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *from* 为 `null` |

### 另请参见

* class [MailAddress](../../../aspose.email/mailaddress/)
* class [InboxRule](../)
* namespace [Aspose.Email.Clients.Exchange](../../inboxrule/)
* assembly [Aspose.Email](../../../)


