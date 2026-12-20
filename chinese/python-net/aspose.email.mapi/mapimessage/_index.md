---
title: "MapiMessage"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 560
url: /zh/python-net/aspose.email.mapi/mapimessage/
---

## MapiMessage class

表示可解析的 Outlook 消息格式文档。

MapiMessage 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MapiMessage() | 初始化一个新的 [MapiMessage](/email/python-net/aspose.email.mapi/mapimessage/) 类的实例。 |
| MapiMessage(format) | 初始化 MapiMessage 类的一个新实例。 |
| MapiMessage(from_address, to, subject, body, format) | 初始化 MapiMessage 类的一个新实例。 |
| MapiMessage(from_address, to, subject, body) | 初始化 MapiMessage 类的一个新实例。 |
## 属性
| 名称 | 描述 |
| :- | :- |
| properties |  |
| code_page |  |
| item_id | 项目 id，用于服务器。 |
| attachments | 获取消息中的附件。 |
| property_stream | 获取属性流。 |
| named_properties | 获取消息的命名属性。 |
| recipients | 获取消息的收件人。 |
| sub_storages | 获取子存储。 |
| named_property_mapping | 获取命名属性映射。 |
| subject_prefix | 获取一个主题前缀，通常指示消息上的某些操作，例如转发时的 "FW: "。 |
| body_type | 获取正文的类型。 |
| body_rtf | 获取或设置 RTF 格式的消息文本。 |
| body_html | 获取消息的 [body_rtf](/email/python-net/aspose.email.mapi/mapimessageitembase/)（如果存在）转换为 HTML 的内容，否则返回空字符串。 |
| companies | 包含与项目关联的公司的名称。 |
| categories | 包含消息对象的关键字或类别。 |
| mileage | 包含与项目关联的里程信息。 |
| billing | 包含与项目关联的计费信息。 |
| sensitivity | 获取 Sensitivity。 |
| message_class | 获取区分大小写的字符串，用于标识发送方定义的消息类，例如 IPM.Note。<br/>            消息类指定消息的类型、目的或内容。 |
| supported_type | 获取受支持的项目类型。 |
| body | 获取消息文本。 |
| subject | 获取或设置消息的主题。 |
| is_signed | 获取一个值，指示消息是否已签名。 |
| is_encrypted | 获取一个值，指示消息是否已加密。 |
| reply_to | 获取或设置回复收件人的名称。 |
| normalized_subject | 获取消息的规范化主题。 |
| display_to | 获取主要（To）消息收件人的显示名称列表，使用分号 (;) 分隔。 |
| display_name_prefix | 获取显示名称的前缀。 |
| display_name | 获取消息的显示名称。 |
| display_cc | 获取所有抄送（CC）消息收件人的显示名称列表，使用分号 (;) 分隔。 |
| display_bcc | 获取所有密送（BCC）消息收件人的显示名称列表，使用分号 (;) 分隔。 |
| sender_email_address | 获取或设置消息发送者的电子邮件地址。 |
| sender_smtp_address | 获取或设置消息发送者的电子邮件地址。 |
| sender_address_type | 获取消息发送者的电子邮件地址类型。 |
| sender_name | 获取或设置消息发送者的显示名称。 |
| transport_message_headers | 获取传输特定的消息信封信息。 |
| internet_message_id | 获取消息的 ID。 |
| conversation_topic | 获取对话线程中第一条消息的主题。 |
| sent_representing_email_address | 获取或设置发送者所代表的消息用户的电子邮件地址。 |
| sent_representing_smtp_address | 获取或设置发送者所代表的消息用户的电子邮件地址。 |
| sent_representing_address_type | 获取发送者所代表的消息用户的地址类型。 |
| sent_representing_name | 获取或设置发送者所代表的消息用户的显示名称。 |
| client_submit_time | 获取或设置日期和时间 <br/>            消息发送者提交消息的时间。 |
| delivery_time | 获取或设置日期和时间 <br/>            消息被投递的时间。 |
| headers | 获取传输消息头部。 |
| flags | 获取消息标志。 |
| read_receipt_requested | 获取或设置一个值，指示是否请求已读回执。 |
| message_format | 获取 Outlook 消息格式。 |
| is_template | 确定该消息是否为 Outlook 模板 (.oft)。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| set_property(pd, value) |  |
| set_property(value) |  |
| try_get_property_string(tag, codepage) |  |
| try_get_property_string(tag) |  |
| 尝试获取属性字符串(tag, value, codepage) |  |
| 尝试获取属性字符串(tag, value) |  |
| 获取属性字符串(tag, codepage) |  |
| 获取属性字符串(tag) |  |
| 设置正文内容(content, content_type) |  |
| 设置正文内容(content, content_type, compression) |  |
| decrypt() |  |
| decrypt(certificate) |  |
| load(file_name) |  |
| load(stream) |  |
| load(stream, options) |  |
| load(file_name, options) |  |
| from_mail_message(file_name) |  |
| from_mail_message(stream) |  |
| from_mail_message(message) |  |
| from_mail_message(message, options) |  |
| load_from_tnef(stream) |  |
| load_from_tnef(file_name) |  |
| is_msg_format(file_name) |  |
| is_msg_format(stream) |  |
| add_custom_property(property, string_name_id) |  |
| add_custom_property(type, data, string_name_id) |  |
| save(file_name, options) |  |
| save(stream, options) |  |
| save(file_name) |  |
| save(stream) |  |
| save_as_tnef(stream) |  |
| save_as_tnef(file_name) |  |
| save_as_template(file_name) |  |
| save_as_template(stream) |  |
| 获取属性(pd) |  |
| 尝试获取属性数据(tag) |  |
| 获取属性字节(tag) |  |
| 获取属性Int32(tag) |  |
| 获取属性Long(tag) |  |
| 获取属性Short(tag) |  |
| 获取属性布尔值(tag) |  |
| 获取属性日期时间(key) |  |
| 存储Unicode是否正常() |  |
| 尝试获取属性日期时间(tag, value) |  |
| 尝试获取属性Long(tag, value) |  |
| 尝试获取属性Int32(tag, value) |  |
| 设置正文RTF(content, compression) |  |
| 设置消息标志(flags) |  |
| 移除属性(tag) |  |
| remove_signature() |  |
| check_signature() |  |
| from_properties(properties) |  |
| remove_attachments(path) |  |
| destroy_attachments(path) |  |
| set_string_property_value(tag, value) |  |
| get_custom_properties() |  |
| to_mapi_message_item() |  |
| to_mail_message(options) |  |
| check_bounced() |  |
| clone() |  |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

