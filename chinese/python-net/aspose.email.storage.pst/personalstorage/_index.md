---
title: "PersonalStorage"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 90
url: /zh/python-net/aspose.email.storage.pst/personalstorage/
---

## PersonalStorage class

提供访问和操作 Microsoft Outlook 使用的 PST（个人存储表）文件的功能。

PersonalStorage 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| root_folder | 获取 PST 的根文件夹。 |
| store | 获取 PST 消息存储。 |
| format | 获取文件格式。 |
| can_write | 获取一个值，指示 <br/>            当前 pst 是否支持写入。 |
| is_unicode | 获取一个值，指示 PST 文件格式是否为 Unicode。<br/>            PST 文件格式有两个版本：Unicode 和 ANSI。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| from_file(file_name) |  |
| from_file(file_name, writable) |  |
| from_file(file_name, load_options) |  |
| from_stream(stream, writable) |  |
| from_stream(stream, load_options) |  |
| from_stream(stream) |  |
| load(file_name) |  |
| load(stream) |  |
| create(file_name, version) |  |
| create(stream, version) |  |
| 创建(stream, version, leave_stream_open) |  |
| 另存为(file_name, format) |  |
| 另存为(stream, format) |  |
| 提取消息(message_info) |  |
| 提取消息(entry_id) |  |
| 提取消息(entry_id) |  |
| 列举消息(entry_id) |  |
| 列举消息(entry_id, start_index, count) |  |
| 提取附件(message_info) |  |
| 提取附件(entry_id) |  |
| 提取收件人(message_info) |  |
| 提取收件人(entry_id) |  |
| 根据ID获取文件夹(entry_id) |  |
| 根据ID获取文件夹(entry_id_string) |  |
| 获取父文件夹(entry_id_string) |  |
| 获取父文件夹(entry_id) |  |
| 创建预定义文件夹(name, default_folder, create_hierarchy) |  |
| 创建预定义文件夹(name, default_folder) |  |
| 移动项(message, new_folder) |  |
| 移动项(folder, new_folder) |  |
| 合并为(source_file_names) |  |
| 合并为(source_streams) |  |
| 拆分为(chunk_size, path) |  |
| 拆分为(criteria, path) |  |
| 拆分为(chunk_size, part_file_name_prefix, path) |  |
| 拆分为(criteria, part_file_name_prefix, path) |  |
| convert_to(format) |  |
| extract_property(entry_id, tag) |  |
| delete_item(entry_id) |  |
| save_message_to_stream(entry_id, stream) |  |
| try_to_save_message(entry_id, stream) |  |
| try_to_get_folder_by_id(entry_id_string, folder) |  |
| find_subfolders(parent_entry_id) |  |
| find_messages(parent_entry_id) |  |
| find_and_extract_soft_deleted_items() |  |
| get_predefined_folder(default_folder) |  |
| get_categories() |  |
| change_message(entry_id, updated_properties) |  |

### 另请参阅

* namespace [aspose.email.storage.pst](/email/python-net/aspose.email.storage.pst/)
* assembly [Aspose.Email](/email/python-net/)

