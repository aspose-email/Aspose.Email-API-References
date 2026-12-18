---
title: "Aspose::Email::Clients::Imap::ImapQueryBuilder 类"
linktitle: "ImapQueryBuilder"
articleTitle: "ImapQueryBuilder"
second_title: "Aspose.Email for C++"
description: "表示用于 IMAP 协议的搜索表达式构建器。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imapquerybuilder/
---

## ImapQueryBuilder class

**Inherits:** Aspose::Email::Tools::Search::MailQueryBuilder

表示用于 IMAP 协议的搜索表达式构建器。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ImapQueryBuilder (2 overloads)](./imapquerybuilder/) | 初始化 ImapQueryBuilder 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CustomSearch](./customsearch/) | 根据扩展的服务器搜索语法搜索邮件。 |
| [get_ESearchParameters](./get_esearchparameters/) | 获取 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| [get_MessageSize](./get_messagesize/) | 获取具有指定大小的邮件。 |
| [get_ModSeq](./get_modseq/) | 修改序列 |
| [get_UniqueId](./get_uniqueid/) | 唯一标识符 |
| [HasFlags](./hasflags/) | 搜索具有指定标志的邮件。 |
| [HasHeader](./hasheader/) | 搜索具有指定字段名的标题且在标题文本（冒号后面的内容）中包含指定字符串的邮件。如果搜索字符串长度为零，则匹配所有具有指定字段名的标题行的邮件，无论其内容如何。 |
| [HasNoFlags](./hasnoflags/) | 搜索具有未指定标志的邮件。 |
| [set_ESearchParameters](./set_esearchparameters/) | 设置 ESEARCH 参数。此方法仅在服务器支持 ESEARCH 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315 |

