---
title: "FolderInfo"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 20
url: /zh/python-net/aspose.email.storage.pst/folderinfo/
---

## FolderInfo class

表示信息<br/>            关于 PST 中的个人文件夹。

FolderInfo 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| FolderInfo() | 初始化 [FolderInfo](/email/python-net/aspose.email.storage.pst/folderinfo/) 类的新实例。 |
## 属性
| 名称 | 描述 |
| :- | :- |
| display_name | 获取文件夹的显示名称。 |
| content_count | 获取文件夹中项目的总数。 |
| content_unread_count | 获取文件夹中未读项目的数量。 |
| has_sub_folders | 获取一个值，指示 Folder 对象是否具有任何子文件夹。 |
| container_class | 获取文件夹对象的容器类。 |
| last_modification_time | 获取最后修改时间。 |
| entry_id | 获取 entry ID。 |
| entry_id_string | 获取 entry ID 的字符串表示形式。 |
| properties | 获取文件夹属性。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| get_sub_folder(name) |  |
| get_sub_folder(name, ignore_case) |  |
| get_sub_folder(name, ignore_case, handle_path_separator) |  |
| get_sub_folders() |  |
| get_sub_folders(kind) |  |
| get_sub_folders(query) |  |
| get_contents(try_to_read_corrupted_contents) |  |
| get_contents() |  |
| get_contents(kind) |  |
| get_contents(query) |  |
| get_contents(start_index, count) |  |
| enumerate_folders() |  |
| enumerate_folders(kind) |  |
| enumerate_messages() |  |
| enumerate_messages(mail_query) |  |
| enumerate_messages(kind) |  |
| enumerate_messages(start_index, count) |  |
| add_sub_folder(name, create_hierarchy) |  |
| add_sub_folder(name) |  |
| add_sub_folder(name, container_class) |  |
| add_sub_folder(name, creation_options) |  |
| merge_with(source_folder) |  |
| merge_with(source_folder, recursive_handler) |  |
| change_messages(entry_id_collection, updated_properties) |  |
| change_messages(updated_properties) |  |
| enumerate_message_objects() |  |
| enumerate_mapi_messages() |  |
| enumerate_messages_entry_id() |  |
| retrieve_full_path() |  |
| add_message(message) |  |
| add_file(file_name, message_class) |  |
| add_mapi_message_item(item) |  |
| add_messages(messages) |  |
| move_contents(new_folder) |  |
| move_subfolders(new_folder) |  |
| delete_child_item(entry_id) |  |
| delete_child_items(entry_id_collection) |  |
| update_message(entry_id, updated_message) |  |
| change_container_class(container_class) |  |
| change_display_name(new_name) |  |
| get_predefined_type(get_for_top_level_parent) |  |

### 另请参阅

* namespace [aspose.email.storage.pst](/email/python-net/aspose.email.storage.pst/)
* assembly [Aspose.Email](/email/python-net/)

