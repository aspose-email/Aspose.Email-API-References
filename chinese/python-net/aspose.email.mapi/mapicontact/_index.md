---
title: "MapiContact"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 330
url: /zh/python-net/aspose.email.mapi/mapicontact/
---

## MapiContact class

表示一个 MAPI 联系人项。

MapiContact 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MapiContact() | 初始化 [MapiContact](/email/python-net/aspose.email.mapi/mapicontact/) 类的新实例 |
| MapiContact(display_name, electonic_address) | 初始化 MapiContact 类的新实例 |
| MapiContact(display_name, electonic_address, company_name) | 初始化 MapiContact 类的新实例 |
| MapiContact(display_name, electonic_address, company_name, primary_telephone_number) | 初始化 MapiContact 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| properties |  |
| code_page |  |
| item_id | 项目 id，用于服务器。 |
| attachments | 获取联系人中的附件。 |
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
| name_info | 这些属性用于指定姓名 <br/>            联系人所代表的人的 |
| personal_info | 指定其他附加的联系人信息 |
| professional_info | 属性用于存储联系人所代表的人的专业 <br/>            详细信息 |
| telephones | 指定电话号码 <br/>            用于联系人 |
| electronic_addresses | 指定最多三个不同的 <br/>            电子邮件地址  <br/>            和三个不同的传真地址 |
| physical_addresses | 指定三个实体地址：<br/>            Home Address、Work Address 和 Other Address。<br/>            其中一个地址可以标记为邮寄地址 |
| events | 指定与联系人关联的事件 |
| other_fields | 指定联系人的其他字段。 |
| photo | 包含联系人照片[MapiContactPhoto](/email/python-net/aspose.email.mapi/mapicontactphoto/)。 |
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
| from_v_card(file_path) |  |
| from_v_card(file_path, encoding) |  |
| from_v_card(stream) |  |
| from_v_card(stream, encoding) |  |
| save(file_path) |  |
| save(file_path, save_format) |  |
| save(file_path, save_options) |  |
| save(stream) |  |
| save(stream, save_format) |  |
| save(stream, save_options) |  |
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
| get_underlying_message() |  |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

