---
title: "EmlSaveOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 190
url: /zh/python-net/aspose.email/emlsaveoptions/
---

## EmlSaveOptions class

允许在将 MailMessage 保存为 Eml 和 Emlx 格式时指定其他选项。

EmlSaveOptions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| EmlSaveOptions(save_type) | 初始化 EmlSaveOptions 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| mail_message_save_type | 表示邮件消息的保存类型。它可以是 eml、msg（ASCII 或 Unicode）、mhtml 或 html 格式。<br/>            默认值为 Eml。 |
| default_eml | 获取用于将消息保存为 Eml 格式的默认选项。 |
| default_emlx | 获取用于将消息保存为 Emlx 格式的默认选项。 |
| default_msg | 获取用于将消息保存为 Msg（ASCII）格式的默认选项。 |
| default_msg_unicode | 获取用于将消息保存为 Msg（Unicode）格式的默认选项。 |
| default_oft | 获取用于将消息保存为 Outlook 模板（Oft）格式的默认选项。 |
| default_mhtml | 获取用于将消息保存为 Mhtml 格式的默认选项。 |
| default_html | 获取用于将消息保存为 Html 格式的默认选项。 |
| file_compatibility_mode | 定义在保存消息时必须进行的内部转换。<br/>            默认值为 FileCompatibilityMode.None。 |
| preserve_signed_content | 获取或设置一个值，指示是否有必要在保存已签名的消息时<br/>            不更改内容以提供正确的数字签名结构。<br/>            默认值为 false。 |
| check_body_content_encoding | 定义在保存时是否需要检查消息正文内容的编码。默认值为 false。 |
| preserve_embedded_message_format | 获取或设置一个值，指示在转换为 MailMessage 时是否需要保留 MSG 格式的 <br/>            嵌入消息。默认值为 false。 |
| boundaries_template | 获取或设置消息的边界模板。<br/>            默认值为 null。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| create_save_options(save_type) |  |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

