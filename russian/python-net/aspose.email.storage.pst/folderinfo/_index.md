---
title: "FolderInfo"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 20
url: /ru/python-net/aspose.email.storage.pst/folderinfo/
---

## FolderInfo class

Представляет информацию<br/> о личной папке в PST.

Тип FolderInfo раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| FolderInfo() | Инициализирует новый экземпляр класса [FolderInfo](/email/python-net/aspose.email.storage.pst/folderinfo/). |
## Свойства
| Имя | Описание |
| :- | :- |
| display_name | Получает отображаемое имя папки. |
| content_count | Получает общее количество элементов в папке. |
| content_unread_count | Получает количество непрочитанных элементов в папке. |
| has_sub_folders | Получает значение, указывающее, имеет ли объект Folder какие-либо подпапки. |
| container_class | Получает класс‑контейнер объекта папки. |
| last_modification_time | Получает время последнего изменения. |
| entry_id | Получает идентификатор записи. |
| entry_id_string | Получает строковое представление идентификатора записи. |
| свойства | Получает свойства папки. |
## Методы
| Имя | Описание |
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
| перечислить_папки(kind) |  |
| enumerate_messages() |  |
| перечислить_сообщения(mail_query) |  |
| перечислить_сообщения(kind) |  |
| перечислить_сообщения(start_index, count) |  |
| добавить_подпапку(name, create_hierarchy) |  |
| добавить_подпапку(name) |  |
| добавить_подпапку(name, container_class) |  |
| добавить_подпапку(name, creation_options) |  |
| объединить_с(source_folder) |  |
| объединить_с(source_folder, recursive_handler) |  |
| изменить_сообщения(entry_id_collection, updated_properties) |  |
| изменить_сообщения(updated_properties) |  |
| перечислить_объекты_сообщений() |  |
| перечислить_mapi_сообщения() |  |
| перечислить_сообщения_entry_id() |  |
| получить_полный_путь() |  |
| добавить_сообщение(message) |  |
| добавить_файл(file_name, message_class) |  |
| добавить_mapi_сообщение_элемент(item) |  |
| добавить_сообщения(messages) |  |
| переместить_содержимое(new_folder) |  |
| переместить_подпапки(new_folder) |  |
| удалить_дочерний_элемент(entry_id) |  |
| удалить_дочерние_элементы(entry_id_collection) |  |
| обновить_сообщение(entry_id, updated_message) |  |
| change_container_class(container_class) |  |
| change_display_name(new_name) |  |
| get_predefined_type(get_for_top_level_parent) |  |

### См. также

* namespace [aspose.email.storage.pst](/email/python-net/aspose.email.storage.pst/)
* assembly [Aspose.Email](/email/python-net/)

