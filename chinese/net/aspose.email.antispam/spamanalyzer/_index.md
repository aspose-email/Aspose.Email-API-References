---
title: "类 SpamAnalyzer"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.AntiSpam.SpamAnalyzer 类。允许应用程序使用自学习贝叶斯过滤器检测垃圾邮件的类。"
type: docs
weight: 230
url: /zh/net/aspose.email.antispam/spamanalyzer/
---
## SpamAnalyzer class

允许应用程序使用自学习贝叶斯过滤器检测垃圾邮件的类。

```csharp
public class SpamAnalyzer
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SpamAnalyzer](spamanalyzer/#constructor)() | 初始化 `SpamAnalyzer` 类的新实例。 |
| [SpamAnalyzer](spamanalyzer/#constructor_1)(Stream) | 初始化 `SpamAnalyzer` 类的新实例。 |
| [SpamAnalyzer](spamanalyzer/#constructor_2)(string) | 初始化 `SpamAnalyzer` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [LoadDatabase](../../aspose.email.antispam/spamanalyzer/loaddatabase/#loaddatabase)(Stream) | 从流中加载贝叶斯数据库。 |
| [LoadDatabase](../../aspose.email.antispam/spamanalyzer/loaddatabase/#loaddatabase_1)(string) | 从文件加载贝叶斯数据库。 |
| [Reset](../../aspose.email.antispam/spamanalyzer/reset/)() | 清除所有统计信息（贝叶斯数据库）。 |
| [SaveDatabase](../../aspose.email.antispam/spamanalyzer/savedatabase/#savedatabase)(Stream) | 将贝叶斯数据库保存到流中。 |
| [SaveDatabase](../../aspose.email.antispam/spamanalyzer/savedatabase/#savedatabase_1)(string) | 将贝叶斯数据库保存到文件中。 |
| [Test](../../aspose.email.antispam/spamanalyzer/test/)(MailMessage) | 分析该消息并返回该消息为垃圾邮件的概率。 |
| [TrainFilter](../../aspose.email.antispam/spamanalyzer/trainfilter/#trainfilter)(MailMessage, bool) | 从指定的消息中学习，判断其来源是垃圾邮件还是非垃圾邮件。 |
| [TrainFilter](../../aspose.email.antispam/spamanalyzer/trainfilter/#trainfilter_1)(MailMessage[], MailMessage[]) | 从指定的多条消息中学习，判断其来源是垃圾邮件还是非垃圾邮件。 |
| [TrainFilter](../../aspose.email.antispam/spamanalyzer/trainfilter/#trainfilter_2)(string, bool) | 从指定的字符串中学习，判断其来源是垃圾邮件还是非垃圾邮件。 |

### 另请参见

* namespace [Aspose.Email.AntiSpam](../../aspose.email.antispam/)
* assembly [Aspose.Email](../../)


