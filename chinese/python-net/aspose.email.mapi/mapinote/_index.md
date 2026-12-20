---
title: "MapiNote"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 630
url: /zh/python-net/aspose.email.mapi/mapinote/
---

## MapiNote class

表示一个 MAPI 便签（"sticky note"）项。

MapiNote 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MapiNote() | 初始化 [MapiNote](/email/python-net/aspose.email.mapi/mapinote/) 类的新实例。 |
| MapiNote(subject, body) | 初始化 MapiNote 类的新实例 |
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
| creation_date | 获取或设置笔记的创建日期 |
| 颜色 | 获取或设置 Note 对象的建议背景颜色 |
| width | 获取或设置可见消息窗口的宽度（像素） |
| 高度 | 获取或设置可见消息窗口的高度（像素） |
| x_position | 获取或设置距离（像素），<br/>            从屏幕左边缘 <br/>            到用户界面显示 Note 对象的距离 |
| y_position | 获取或设置距离（像素），<br/>            从屏幕顶部边缘 <br/>            到用户界面显示 Note 对象的距离 |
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

