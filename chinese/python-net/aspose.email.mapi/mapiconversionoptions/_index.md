---
title: "MapiConversionOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 490
url: /zh/python-net/aspose.email.mapi/mapiconversionoptions/
---

## MapiConversionOptions class

此类允许用户在从 MailMessage 转换为 MapiMessage 时指定附加选项。

MapiConversionOptions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MapiConversionOptions() | 初始化 [MapiConversionOptions](/email/python-net/aspose.email.mapi/mapiconversionoptions/) 类的新实例。 |
| MapiConversionOptions(format) | 初始化 MapiConversionOptions 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| format | 表示 Outlook 消息格式。 |
| preserve_signature | 如果要保留签名，请设置为 true。 |
| remove_signature | 获取或设置一个值，指示在转换时是否会移除签名。 |
| use_body_compression | 如果需要 RTF 正文压缩，请设置为 true。 |
| preserve_original_dates | 获取或设置一个值，指示在转换消息时是否需要生成 <br/>            新的保存和修改日期。 |
| preserve_empty_dates | 获取或设置一个值，指示在转换消息时是否需要生成 <br/>            新的保存和修改日期。 |
| preserve_original_addresses | 获取或设置一个值，指示是否需要保留 <br/>            邮件地址的原始值（不进行验证）。 |
| preserve_embedded_message_format | 获取或设置一个值，指示在转换为 MapiMessage 时是否需要保留 <br/>            嵌入消息的 EML 格式。默认值为 false。 |
| ascii_format | 返回 OutlookMessageFormat 为 ASCII 的 MapiConversionOptions（PreserveSignature 为 False，UseBodyCompression 为 False）。 |
| unicode_format | 返回 OutlookMessageFormat 为 Unicode 的 MapiConversionOptions（PreserveSignature 为 False，UseBodyCompression 为 False）。 |
| forced_rtf_body_for_appointment | 获取或设置一个值，指示是否需要为约会使用强制 RTF 正文。<br/>            默认值为 true。 |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

