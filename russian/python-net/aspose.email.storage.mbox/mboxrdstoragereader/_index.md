---
title: "MboxrdStorageReader"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 70
url: /ru/python-net/aspose.email.storage.mbox/mboxrdstoragereader/
---

## MboxrdStorageReader class

Представляет читатель хранилища формата mboxrd, этот формат используется в Thunderbird и других почтовых клиентах.

Тип MboxrdStorageReader раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MboxrdStorageReader(stream, options) | Инициализирует новый экземпляр класса MboxrdStorageReader |
| MboxrdStorageReader(file_name, options) | Инициализирует новый экземпляр класса MboxrdStorageReader |
## Свойства
| Имя | Описание |
| :- | :- |
| base_stream | Получает базовый поток. |
| current_data_size | Получает количество байтов, читаемых методом ReadNextMessage. |
## Методы
| Имя | Описание |
| :- | :- |
| create_reader(stream, options) |  |
| create_reader(file_name, options) |  |
| enumerate_messages() |  |
| enumerate_messages(query) |  |
| перечислить_сообщения(start_index, count) |  |
| enumerate_messages(options) |  |
| enumerate_messages(options, query) |  |
| enumerate_messages(options, start_index, count) |  |
| enumerate_message_info() |  |
| enumerate_message_info(query) |  |
| enumerate_message_info(start_index, count) |  |
| split_into(chunk_size, output_path) |  |
| split_into(chunk_size, output_path, part_file_name_prefix) |  |
| read_next_message(from_marker) |  |
| read_next_message(options) |  |
| read_next_message(from_marker, options) |  |
| read_next_message() |  |
| extract_message(id, options) |  |
| next_message() |  |
| get_total_items_count() |  |

### См. также

* namespace [aspose.email.storage.mbox](/email/python-net/aspose.email.storage.mbox/)
* assembly [Aspose.Email](/email/python-net/)

