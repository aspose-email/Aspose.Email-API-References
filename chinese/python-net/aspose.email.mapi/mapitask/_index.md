---
title: "MapiTask"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 730
url: /zh/python-net/aspose.email.mapi/mapitask/
---

## MapiTask class

表示一个 MAPI 任务项。

MapiTask 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MapiTask() | 初始化 [MapiTask](/email/python-net/aspose.email.mapi/mapitask/) 类的新实例。 |
| MapiTask(subject, body, start_date, due_date) | 初始化 MapiTask 类的新实例 |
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
| percent_complete | 获取或设置用户在任务上已完成的进度。 |
| actual_effort | 获取或设置分钟数，<br/>            用户实际在任务上花费的时间。 |
| estimated_effort | 获取或设置分钟数，<br/>            用户预计在任务上工作的时间。 |
| due_date | 获取或设置用户期望任务工作完成的日期，<br/>            即任务应完成的日期。 |
| start_date | 获取或设置用户期望任务工作开始的日期，<br/>            即任务应开始的日期。 |
| date_completed | 获取或设置用户完成任务工作的日期，<br/>            即任务完成的日期。 |
| last_update | 获取或设置对 Task 对象所做的最<br/>            近一次更改的日期和时间。 |
| recurrence | 获取或设置重复属性。 |
| history | 获取或设置更改类型 <br/>            对 Task 对象最近一次所做的。 |
| users | 获取或设置有关任务用户的信息。 |
| status | 获取或设置用户在任务上的进度状态。 |
| mode | 获取或设置 Task 对象的分配状态。 |
| state | 获取或设置当前分配 <br/>            状态的 Task 对象。 |
| priority | 获取或设置 Task 对象的当前优先级。 |
| acceptance_state | 获取或设置任务的接受状态。 |
| flags | 获取 Task 对象的指示标志。 |
| reminder_time | 获取或设置提醒的初始触发时间 |
| reminder_set | 获取或设置一个值，指示对象上是否已设置提醒 |
| reminder_file_parameter | 指定当提醒逾期时客户端应播放的声音的完整路径。 |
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
| save(stream, save_format) |  |
| save(file_path, save_format) |  |
| 从_v_todo(file_path) |  |
| 从_v_todo(file_path, detect_encoding) |  |
| 从_v_todo(stream) |  |
| 从_v_todo(stream, detect_encoding) |  |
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

