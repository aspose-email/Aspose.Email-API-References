---
title: "MsgSaveOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 590
url: /zh/python-net/aspose.email/msgsaveoptions/
---

## MsgSaveOptions class

此类允许用户在以 Msg（ASCII）和 Msg（Unicode）格式保存 MailMessage 时指定其他设置。

MsgSaveOptions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MsgSaveOptions(save_type) | 初始化 MsgSaveOptions 类的新实例 |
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
| preserve_original_dates | 获取或设置一个值，指示在保存消息时是否需要生成 <br/>            新的保存和修改日期。<br/>            默认值为 true，表示创建和修改日期将不会设置为 DateTime.Now。 |
| preserve_signature | 如果要保留签名，请设置为 true。 |
| save_as_template | 如果需要保存为 Outlook 文件模板（OFT 格式），请设置为 true。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| create_save_options(save_type) |  |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

