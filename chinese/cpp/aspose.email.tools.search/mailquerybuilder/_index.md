---
title: "Aspose::Email::Tools::Search::MailQueryBuilder 类"
linktitle: "MailQueryBuilder"
articleTitle: "MailQueryBuilder"
second_title: "Aspose.Email for C++"
description: "表示搜索表达式的构建器。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.tools.search/mailquerybuilder/
---

## MailQueryBuilder class

表示搜索表达式的构建器。

注意：默认情况下，结果是所有匹配这些键的消息的交集（AND 功能）。若要通过 OR 功能连接键，请使用此类的 Or() 方法。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailQueryBuilder (2 overloads)](./mailquerybuilder/) | 初始化 MailQueryBuilder 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Clear](./clear/) | 清除查询。 |
| [get_Bcc](./get_bcc/) | 获取用于查找在信封结构的 BCC 字段中包含指定字符串的消息的字段。 |
| [get_Body](./get_body/) | 获取用于查找在消息正文中包含指定字符串的消息的字段。 |
| [get_Cc](./get_cc/) | 获取用于查找在信封结构的 CC 字段中包含指定字符串的消息的字段。 |
| [get_DefaultEncoding](./get_defaultencoding/) | 获取查询构建器的默认编码（字符集）。 |
| [get_From](./get_from/) | 获取用于查找在信封结构的 FROM 字段中包含指定字符串的消息的字段。 |
| [get_InternalDate](./get_internaldate/) | 获取用于按内部日期查找消息的字段。 |
| [get_KeyCollection](./get_keycollection/) | 获取键集合。 |
| [get_OrderByCollection](./get_orderbycollection/) | 获取键集合。 |
| [get_SentDate](./get_sentdate/) | 获取用于按发送日期查找消息的字段。 |
| [get_Subject](./get_subject/) | 获取用于查找在信封结构的 SUBJECT 字段中包含指定字符串的消息的字段。 |
| [get_Text](./get_text/) | 获取允许在标题（主题、发件人、收件人、抄送）和邮件正文中查找包含指定字符串的消息的字段。 |
| [get_To](./get_to/) | 获取允许在信封结构的 TO 字段中查找包含指定字符串的消息的字段。 |
| [GetOptions](./getoptions/) |  |
| [GetQuery](./getquery/) | 获取查询。 |
| [Or](./or/) | 搜索匹配任一搜索键的消息。提供两个表达式之间的析取（OR）。 |

