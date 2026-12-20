---
title: "IGraphClient"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 110
url: /ru/python-net/aspose.email.clients.graph/igraphclient/
---

## IGraphClient class

Представляет интерфейс для клиента Exchange REST.

Тип IGraphClient раскрывает следующие члены:
## Свойства
| Имя | Описание |
| :- | :- |
| multiple_services_token_provider | Получает или задает объект, позволяющий получать OAuth токен доступа. |
| token_provider | Получает или задает объект, позволяющий получать OAuth токен доступа. |
| timeout | Получает или задает количество миллисекунд, которое следует ждать до истечения времени операции.<br/>            Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| tenant_id | Получает или задает идентификатор арендатора |
| resource_id | Получает или задает идентификатор ресурса.<br/>            Например, для пользователей это может быть имя пользователя (UPN) или идентификатор пользователя |
| end_point | Получает или задает конечную точку Microsoft Graph REST API.<br/>            Если не указано, значение по умолчанию — "https://graph.microsoft.com". |
| resource | Получает или задает тип ресурса. |
## Методы
| Имя | Описание |
| :- | :- |
| list_folders() |  |
| list_folders(id) |  |
| create_folder(folder_name) |  |
| create_folder(parent_folder_id, folder_name) |  |
| list_messages(id) |  |
| list_messages(id, page, query) |  |
| update_calendar_item(mapi_calendar) |  |
| update_calendar_item(mapi_calendar, update_settings) |  |
| create_message(folder_id, message) |  |
| create_message(folder_id, message) |  |
| update_message(message) |  |
| update_message(message, update_settings) |  |
| update_message(message) |  |
| update_message(message, update_settings) |  |
| send(item_id) |  |
| send(message) |  |
| send(message, save_to_sent_items) |  |
| send(message) |  |
| create_or_update_override(sender, classify_as) |  |
| create_or_update_override(classification_override) |  |
| update_task(task) |  |
| обновить_задачу(task, обновить_настройки) |  |
| удалить(id) |  |
| получить_папку(id) |  |
| обновить_папку(folder_info) |  |
| скопировать_папку(new_parent_id, item_id) |  |
| переместить_папку(new_parent_id, item_id) |  |
| список_контактов(id) |  |
| список_элементов_календаря(id) |  |
| получить_элемент_календаря(id) |  |
| создать_элемент_календаря(cal_id, mapi_calendar) |  |
| получить_контакт(id) |  |
| создать_вложение(parent_id, attachment) |  |
| получить_вложение(id) |  |
| удалить_вложение(id) |  |
| список_вложений(id) |  |
| получить_сообщение(id) |  |
| создать_контакт(folder_id, contact) |  |
| обновить_контакт(contact) |  |
| отправить_в_mime(message) |  |
| скопировать_сообщение(new_parent_id, item_id) |  |
| переместить_сообщение(new_parent_id, item_id) |  |
| установить_прочитанным(item_id) |  |
| список_категорий() |  |
| создать_категорию(display_name, preset) |  |
| обновить_категорию(category) |  |
| fetch_category(item_id) |  |
| update_override(classification_override) |  |
| list_overrides() |  |
| fetch_notebook(item_id) |  |
| create_notebook(notebook) |  |
| list_notebooks() |  |
| copy_notebook(item_id, group_id, rename_as) |  |
| get_one_note_operation_status(operation_id) |  |
| list_calendars() |  |
| list_task_lists() |  |
| get_task_list(id) |  |
| create_task_list(task_list) |  |
| update_task_list(task_list) |  |
| delete_task_list(id) |  |
| list_tasks(id) |  |
| fetch_task(id) |  |
| create_task(task, task_list_uri) |  |

### См. также

* namespace [aspose.email.clients.graph](/email/python-net/aspose.email.clients.graph/)
* assembly [Aspose.Email](/email/python-net/)

