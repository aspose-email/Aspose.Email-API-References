---
title: "MhtSaveOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 530
url: /zh/python-net/aspose.email/mhtsaveoptions/
---

## MhtSaveOptions class

允许在将 MailMessage 保存为 Mhtml 格式时指定其他选项。

MhtSaveOptions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MhtSaveOptions() | 初始化此类的新实例，可用于以 MHTML 格式保存 MailMessage。 |
## 属性
| 名称 | 描述 |
| :- | :- |
| mail_message_save_type |  |
| default_eml |  |
| default_emlx |  |
| default_msg |  |
| default_msg_unicode |  |
| default_oft |  |
| default_mhtml |  |
| default_html |  |
| rendered_contact_fields | 定义将在输出 mhtml 中包含的联系人字段组。<br/>            默认值为 ContactFieldsSet.AllExisting。 |
| css_styles | 获取或设置格式化程序的附加 CSS 样式。 |
| default_page_header_format | 默认页面标题格式。 |
| default_header_format | 默认标题行格式。 |
| before_headers_format | 标题之前的格式。 |
| after_headers_format | 标题之后的格式。 |
| rendering_headers | 获取用于渲染的标题列表。 |
| timeout | 限制在 Mht 中保存时格式化消息的时间（毫秒）。<br/>            默认值 3 秒。 |
| mht_format_options | 定义以 MHTML 格式保存时的附加选项。<br/>            默认值为 MhtFormatOptions.WriteHeader | MhtFormatOptions.WriteOutlineAttachments. |
| preserve_original_boundaries | 定义在保存邮件时是否需要保留原始边界。 |
| check_body_content_encoding | 定义在保存时是否需要检查消息正文内容的编码。默认值为 false。 |
| save_attachments | 获取或设置指示是否保存附件的值。 |
| preserve_original_date | 定义在保存邮件时是否需要保留原始日期。<br/>            默认值为 true。 |
| skip_inline_images | 定义在保存为 mhtml 时是否跳过图像上的引用。<br/>            默认值为 false。 |
| save_all_headers | 定义是否需要在输出的 mhtml 中保存所有标头。<br/>            默认值为 false。 |
| saved_headers | 获取将在已保存的 mhtml 内容中出现的标头列表。<br/>            默认值为空列表。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| create_save_options(save_type) |  |

### 另请参阅

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

