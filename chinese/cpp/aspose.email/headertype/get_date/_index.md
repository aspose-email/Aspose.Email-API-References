---
title: "Aspose::Email::HeaderType::get_Date 方法"
linktitle: "get_Date"
articleTitle: "get_Date"
second_title: "Aspose.Email for C++"
description: "此标头指定日期（和时间），通常是消息撰写和发送的日期。"
type: docs
weight: 90
url: /zh/cpp/aspose.email/headertype/get_date/
---

## get_Date {#get_date}

此头部指定日期（和时间），通常是消息撰写并发送的日期。在 X.400 邮件系统中，是消息提交的时间。一些互联网邮件系统也使用消息提交的日期。如果发送方的计算机省略了此头部，邮件服务器甚至路径上的其他机器可能会添加它。您可能不知道的是，"Date:" 行的信息来自发送方计算机的时间，可能设置不正确。此外，"Date:" 头部通常不表示消息发送的时间，而仅表示撰写的时间。日期格式为：3 个字符的星期几（Sun - Sat），日期号（1-31）dd，3 个字符的月份名称，4 位年份 yyyy，随后是时间（24 小时制）hh:mm:ss 和时区 zzz。时区（zzz）可以是 3 个字符的时区缩写，或相对于 UTC（协调世界时——旧格林威治标准时间）的本地时差（小时和分钟）。"-" 表示西侧，"+" 表示东侧。似乎没有标准的时区定义。许多 UNIX 版本支持大量缩写，我找到的最完整列表是 GNU tar 手册中的 Timezone 项以及 Perl 日期处理模块 TIMEZONES 的文档。

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_Date()
```

