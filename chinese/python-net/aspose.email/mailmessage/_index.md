---
title: "MailMessage"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 470
url: /zh/python-net/aspose.email/mailmessage/
---

## MailMessage class



MailMessage 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MailMessage(from_address, to) | 初始化 MailMessage 类的新实例 |
| MailMessage() | 初始化一个新的 [MailMessage](/email/python-net/aspose.email/mailmessage/) 类实例 |
| MailMessage(from_address, to, subject, body) | 初始化 MailMessage 类的新实例 |
| MailMessage(from_address, to) | 初始化 MailMessage 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| 前言 | 获取或设置前言文本。<br/>            它位于第一个边界之前<br/>            通常包含对非 MIME 合规阅读器的说明性注释。 |
| 结语 | 获取或设置结语文本。<br/>            它位于最后一个边界之后。 |
| preferred_text_encoding | 获取或设置所有文本属性的首选编码 |
| from_address | 获取或设置发件人地址 |
| sender | 获取或设置发送者地址 |
| reverse_path | 获取或设置 ReversePath 地址 |
| reply_to_list | 获取或设置用于回复邮件的地址列表 <br/>             |
| to | 获取或设置包含消息收件人的地址集合 <br/>             |
| bcc | 获取或设置包含消息密送收件人的地址集合 <br/>             |
| cc | 获取或设置包含抄送收件人的地址集合 <br/>             |
| priority | 获取或设置消息的优先级 |
| sensitivity | 获取或设置消息的敏感度 |
| delivery_notification_options | 获取或设置投递通知 |
| subject | 获取或设置主题行 |
| time_zone_offset | 获取或设置协调世界时 (UTC) <br/>            消息日期的偏移量。<br/>            此属性定义时区差异， <br/>            即本地时间与 UTC 之间的差距。 |
| date | 获取或设置消息的日期 |
| message_id | 获取或设置消息 ID |
| x_mailer | 获取或设置创建电子邮件的 X-Mailer 软件 <br/>             |
| subject_encoding | 获取或设置主题的编码 |
| headers | 获取消息的标题集合 |
| html_body | 获取或设置 HTML 正文 |
| body | 获取或设置消息正文的纯文本表示。<br/>            如果消息中存在 text/plain 部分，属性返回其文本数据。<br/>            否则，属性返回 HtmlBody 属性的文本内容，且不包含 HTML 标记。 |
| body_encoding | 获取或设置正文的编码 |
| is_body_html | 获取或设置一个值，指示 <br/>            消息正文是否为 HTML |
| is_signed | 获取一个值，指示消息是否已签名。 |
| is_encrypted | 获取一个值，指示消息是否已加密。 |
| is_read_only | 获取一个值，指示 <br/>            消息是否为只读 |
| item_id | 表示邮箱中邮件的标识信息。 |
| is_draft | 获取或设置指示消息是否已发送的值。 |
| attachments | 获取消息的附件集合 |
| linked_resources | 获取消息的链接资源集合 |
| alternate_views | 获取消息的备用视图集合 |
| body_type | 获取正文的类型。 |
| original_is_tnef | 获取一个值，指示 <br/>            原始 EML 消息是否为 TNEF 格式。 |
| read_receipt_to | 获取或设置已读回执地址。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| load(file_name) |  |
| load(stream) |  |
| load(file_name, options) |  |
| load(stream, options) |  |
| validate_message(file_name) |  |
| validate_message(stream) |  |
| save(file_name) |  |
| save(file_name, options) |  |
| save(stream, options) |  |
| save(stream) |  |
| attach_signature(certificate, detached) |  |
| attach_signature(certificate) |  |
| check_signature(file_name) |  |
| check_signature(stream) |  |
| check_signature() |  |
| decrypt() |  |
| decrypt(certificate) |  |
| encrypt(certificate) |  |
| encrypt(certificates) |  |
| get_alternate_view_content(media_type) |  |
| import_from_stream(stream) |  |
| clone() |  |
| recompose_tnef_content() |  |
| set_html_body(value, detect_encoding) |  |
| get_html_body_text(show_url) |  |
| create_read_receipt(from_address, body_text) |  |
| add_alternate_view(view) |  |
| add_attachment(attachment) |  |
| remove_signature() |  |
| check_bounced() |  |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

