---
title: "MapiCalendar"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 140
url: /zh/python-net/aspose.email.mapi/mapicalendar/
---

## MapiCalendar class

表示 MAPI 日历项。

MapiCalendar 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MapiCalendar() | 初始化 [MapiCalendar](/email/python-net/aspose.email.mapi/mapicalendar/) 类的新实例 |
| MapiCalendar(location, summary, description, start_date, end_date) | 初始化 MapiCalendar 类的新实例 |
| MapiCalendar(location, summary, description, start_date, end_date, organizer, attendees) | 初始化 MapiCalendar 类的新实例 |
| MapiCalendar(location, summary, description, start_date, end_date, organizer, attendees) | 初始化 MapiCalendar 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| properties |  |
| code_page |  |
| item_id | 项目 id，用于服务器。 |
| attachments | 获取附件集合。 |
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
| organizer | 获取或设置组织者。 |
| reminder_delta | 获取或设置提醒首次逾期时间与 Calendar 对象开始时间之间的间隔（单位：分钟） |
| reminder_set | 获取或设置一个值，指示对象上是否已设置提醒 |
| reminder_file_parameter | 指定当提醒逾期时客户端应播放的声音的完整路径。 |
| appointment_counter_proposal | 获取或设置一个值，指示 Meeting Response 对象是否为反提议。 |
| client_intent | 获取或设置用户在此 Meeting 对象上采取的操作。 |
| start_date_time_zone | 获取或设置指示 StartDate 属性时区的时区信息。 |
| end_date_time_zone | 获取或设置指示 EndDate 属性时区的时区信息。 |
| attendees | 获取或设置与会者 |
| recurrence | 获取或设置循环属性 |
| is_all_day | 获取或设置一个值，指示事件是否为全天事件 |
| key_words | 获取或设置日历对象的类别 |
| start_date | 获取或设置事件的开始日期和时间。<br/>            如果未设置日期，将返回 datetime 的默认值。 |
| 结束日期 | 获取或设置事件的结束日期和时间。<br/>            如果未设置日期，将返回 datetime 的默认值。 |
| sequence | 获取或设置序列号 |
| busy_status | 获取或设置忙碌状态 |
| 位置 | 获取或设置事件的位置 |
| uid | 获取唯一标识符 |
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
| save(file_path, save_options) |  |
| save(stream, save_options) |  |
| save(file_path) |  |
| save(file_path, save_format) |  |
| save(stream) |  |
| save(stream, save_format) |  |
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

