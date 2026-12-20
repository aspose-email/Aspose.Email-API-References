---
title: "MboxoStorageReader"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 60
url: /zh/python-net/aspose.email.storage.mbox/mboxostoragereader/
---

## MboxoStorageReader class

表示 mboxo 格式的存储读取器，该格式被 Eudora 使用。

MboxoStorageReader 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| MboxoStorageReader(stream, options) | 初始化 MboxoStorageReader 类的新实例 |
| MboxoStorageReader(file_name, options) | 初始化 MboxoStorageReader 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| base_stream | 获取基础流。 |
| current_data_size | 获取由 ReadNextMessage 方法读取的字节数。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| create_reader(stream, options) |  |
| create_reader(file_name, options) |  |
| enumerate_messages() |  |
| enumerate_messages(query) |  |
| enumerate_messages(start_index, count) |  |
| enumerate_messages(options) |  |
| enumerate_messages(options, query) |  |
| enumerate_messages(options, start_index, count) |  |
| enumerate_message_info() |  |
| enumerate_message_info(query) |  |
| enumerate_message_info(start_index, count) |  |
| split_into(chunk_size, output_path) |  |
| split_into(chunk_size, output_path, part_file_name_prefix) |  |
| read_next_message(from_marker, options) |  |
| read_next_message() |  |
| read_next_message(from_marker) |  |
| read_next_message(options) |  |
| extract_message(id, options) |  |
| next_message() |  |
| get_total_items_count() |  |

### 另请参阅

* namespace [aspose.email.storage.mbox](/email/python-net/aspose.email.storage.mbox/)
* assembly [Aspose.Email](/email/python-net/)

