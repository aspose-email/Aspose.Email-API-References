---
title: "Aspose::Email::AntiSpam::SpamAnalyzer::TrainFilter 方法"
linktitle: "TrainFilter"
articleTitle: "TrainFilter"
second_title: "Aspose.Email for C++"
description: "从指定的消息中学习，判断其是垃圾邮件还是非垃圾邮件来源。"
type: docs
weight: 60
url: /zh/cpp/aspose.email.antispam/spamanalyzer/trainfilter/
---

## TrainFilter (1 of 3) {#trainfilter_1}

从指定的消息中学习，判断其是垃圾邮件还是非垃圾邮件来源。

**Returns:** void Aspose::Email::AntiSpam::

```cpp
TrainFilter(System::ArrayPtr< System::SharedPtr < MailMessage >> ham, System::ArrayPtr< System::SharedPtr < MailMessage >> spam)
```

| 参数 | 描述 |
| --- | --- |
| ham | 用于训练贝叶斯过滤器的非垃圾邮件 MailMessage 对象数组。 |
| spam | 用于训练贝叶斯过滤器的垃圾邮件 MailMessage 对象数组。 |

---

## TrainFilter (2 of 3) {#trainfilter_2}

从指定的邮件中学习其是垃圾邮件还是非垃圾邮件来源。

**Returns:** void Aspose::Email::AntiSpam::

```cpp
TrainFilter(System::SharedPtr < MailMessage > message, bool isSpam)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 指向表示用于训练贝叶斯过滤器的邮件的 MailMessage 对象的引用。 |
| isSpam | 如果该邮件是垃圾邮件则为 true；如果是合法邮件则为 false。 |

---

## TrainFilter (3 of 3) {#trainfilter_3}

从指定的字符串中学习其是垃圾邮件还是非垃圾邮件来源。

**Returns:** void Aspose::Email::AntiSpam::

```cpp
TrainFilter(System::String text, bool isSpam)
```

| 参数 | 描述 |
| --- | --- |
| 文本 | 用于训练贝叶斯过滤器的字符串值。 |
| isSpam | 如果指定的文本是垃圾邮件则为 true；如果是合法文本则为 false。 |

