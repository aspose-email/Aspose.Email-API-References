---
title: "SpamAnalyzer.TrainFilter"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SpamAnalyzer 方法。从指定的消息中学习，将其视为垃圾邮件或非垃圾邮件来源"
type: docs
weight: 60
url: /zh/net/aspose.email.antispam/spamanalyzer/trainfilter/
---
## TrainFilter(MailMessage[], MailMessage[]) {#trainfilter_1}

从指定的多条消息中学习，判断其来源是垃圾邮件还是非垃圾邮件。

```csharp
public void TrainFilter(MailMessage[] ham, MailMessage[] spam)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 正常邮件 | MailMessage[] | 用于训练贝叶斯过滤器的非垃圾邮件 MailMessage 对象数组。 |
| 垃圾邮件 | MailMessage[] | 用于训练贝叶斯过滤器的垃圾邮件 MailMessage 对象数组。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *ham* 或 *spam* 为 null。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)

---

## TrainFilter(MailMessage, bool) {#trainfilter}

从指定的消息中学习，判断其来源是垃圾邮件还是非垃圾邮件。

```csharp
public void TrainFilter(MailMessage message, bool isSpam)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 一个引用，指向表示用于训练贝叶斯过滤器的消息的 MailMessage 对象。 |
| isSpam | 布尔 | 如果消息是垃圾邮件则为 true；如果是合法消息则为 false。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *message* 为 null。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)

---

## TrainFilter(string, bool) {#trainfilter_2}

从指定的字符串中学习，判断其来源是垃圾邮件还是非垃圾邮件。

```csharp
public void TrainFilter(string text, bool isSpam)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文本 | 字符串 | 用于训练贝叶斯过滤器的字符串值。 |
| isSpam | 布尔 | 如果指定的文本是垃圾邮件则为 true；如果是合法文本则为 false。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *text* 为 null。 |

### 另请参见

* class [SpamAnalyzer](../)
* namespace [Aspose.Email.AntiSpam](../../spamanalyzer/)
* assembly [Aspose.Email](../../../)


