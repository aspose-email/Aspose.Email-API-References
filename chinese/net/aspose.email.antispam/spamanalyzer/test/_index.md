---
title: "SpamAnalyzer.Test"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SpamAnalyzer 方法。分析消息并返回该消息为垃圾邮件的概率"
type: docs
weight: 50
url: /zh/net/aspose.email.antispam/spamanalyzer/test/
---
## SpamAnalyzer.Test method

分析该消息并返回该消息为垃圾邮件的概率。

```csharp
public double Test(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | MailMessage 用于测试消息为垃圾邮件的概率。 |

### 返回值

一个在 0-1 范围内的 double 值，其中 0 对应“绝对非垃圾邮件”（垃圾邮件概率 0%），1 对应“绝对垃圾邮件”（垃圾邮件概率 100%）。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *message* 为 null。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)


