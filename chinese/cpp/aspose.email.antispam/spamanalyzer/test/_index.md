---
title: "Aspose::Email::AntiSpam::SpamAnalyzer::Test 方法"
linktitle: "Test"
articleTitle: "Test"
second_title: "Aspose.Email for C++"
description: "分析消息并返回该消息为垃圾邮件的概率。"
type: docs
weight: 50
url: /zh/cpp/aspose.email.antispam/spamanalyzer/test/
---

## Test {#test}

分析消息并返回该消息为垃圾邮件的概率。

**Returns:** A double value in 0-1 range, where 0 corresponds to "definitely non-spam" (0% spam probability) and 1 corresponds to "definitely spam" (100% spam probability).

```cpp
Test(System::SharedPtr < MailMessage > message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 用于测试邮件被标记为垃圾邮件概率的 MailMessage。 |

