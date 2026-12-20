---
title: "类 Criteria"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Google.Criteria 类。消息匹配条件。"
type: docs
weight: 14300
url: /zh/net/aspose.email.clients.google/criteria/
---
## Criteria class

消息匹配条件。

```csharp
public class Criteria
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Criteria](criteria/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ExcludeChats](../../aspose.email.clients.google/criteria/excludechats/) { get; set; } | 响应是否应排除聊天。 |
| [From](../../aspose.email.clients.google/criteria/from/) { get; set; } | 发件人的显示名称或电子邮件地址。 |
| [HasAttachment](../../aspose.email.clients.google/criteria/hasattachment/) { get; set; } | 消息是否有任何附件。 |
| [NegatedQuery](../../aspose.email.clients.google/criteria/negatedquery/) { get; set; } | 仅返回不匹配指定查询的消息。支持与 Gmail 搜索框相同的查询格式。例如，"from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread"。 |
| [Query](../../aspose.email.clients.google/criteria/query/) { get; set; } | 仅返回匹配指定查询的消息。支持与 Gmail 搜索框相同的查询格式。例如，"from:someuser@example.com rfc822msgid:somemsgid@example.com is:unread"。 |
| [Size](../../aspose.email.clients.google/criteria/size/) { get; set; } | 整个 RFC822 消息的大小（字节），包括所有标题和附件。 |
| [SizeComparison](../../aspose.email.clients.google/criteria/sizecomparison/) { get; set; } | 消息大小（字节）应如何相对于 size 字段。 |
| [Subject](../../aspose.email.clients.google/criteria/subject/) { get; set; } | 在消息主题中找到的大小写不敏感短语。会去除前后空白并折叠相邻空格。 |
| [To](../../aspose.email.clients.google/criteria/to/) { get; set; } | 收件人的显示名称或电子邮件地址。包括 "to"、"cc" 和 "bcc" 头字段中的收件人。您可以仅使用电子邮件地址的本地部分。例如，"example" 和 "example@" 都匹配 "example@gmail.com"。此字段大小写不敏感。 |

### 另请参见

* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


