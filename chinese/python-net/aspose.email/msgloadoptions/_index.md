---
title: "MsgLoadOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 580
url: /zh/python-net/aspose.email/msgloadoptions/
---

## MsgLoadOptions class

允许在从 Msg 格式加载 MailMessage 时指定其他选项。

MsgLoadOptions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MsgLoadOptions() | 初始化此类的新实例，可用于从 Msg 格式加载 MailMessage。 |
## 属性
| 名称 | 描述 |
| :- | :- |
| preferred_text_encoding | 获取或设置消息的首选编码。<br/>            强制设置消息主题和正文的首选编码。<br/>            默认值为 null。 |
| message_format | 表示邮件消息的格式。它可以是 eml、msg 或 mhtml 格式。<br/>            默认值为 Eml。 |
| preserve_embedded_message_format | 获取或设置一个值，指示在加载时是否需要保留嵌入的消息的格式。<br/>            默认值为 false。 |
| remove_signature | 获取或设置一个值，指示在加载时是否会移除签名。 |
| preserve_tnef_attachments | 控制加载 TNEF 附件的行为。默认值为 false。 |
| decode_signed_content | 获取或设置一个值，指示是否对已签名的消息进行解码。 |
| keep_original_email_addresses | 获取或设置一个值，指示是否需要保留原始电子邮件地址。 |
| preserve_rtf_content | 获取或设置一个值，指示是否需要在 MailMessage 中保留 RTF 正文。 |
| timeout | 限制在转换期间格式化消息的时间（毫秒）。<br/>            默认值为 3 秒。 |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

