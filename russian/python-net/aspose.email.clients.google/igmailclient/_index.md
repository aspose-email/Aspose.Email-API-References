---
title: "IGmailClient"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 230
url: /ru/python-net/aspose.email.clients.google/igmailclient/
---

## IGmailClient class

Представляет интерфейс клиента Gmail.

Тип IGmailClient раскрывает следующие члены:
## Свойства
| Имя | Описание |
| :- | :- |
| access_token | Получает или задает токен доступа OAuth 2.0 |
| timeout | Получает или задает количество миллисекунд, которое следует ждать до истечения времени операции.<br/>            Значение по умолчанию — 100 000 миллисекунд (100 секунд). |
| default_email | Получает адрес электронной почты по умолчанию |
## Методы
| Имя | Описание |
| :- | :- |
| list_calendars() |  |
| list_calendars(min_access_role, show_hidden) |  |
| create_calendar(calendar) |  |
| create_calendar(calendar, use_color_rgb_format) |  |
| update_calendar(calendar) |  |
| update_calendar(calendar, use_color_rgb_format) |  |
| move_appointment(source_calendar_id, destination_calendar_id, appointment_id) |  |
| move_appointment(source_calendar_id, destination_calendar_id, appointment_id, send_notifications) |  |
| get_contact(contact_uri) |  |
| get_contact(contact) |  |
| get_photo(photo) |  |
| get_photo(photo_uri) |  |
| create_contact(contact) |  |
| create_contact(contact, email_address) |  |
| append_message(msg) |  |
| append_message(msg, label_name) |  |
| delete_message(id, move_to_trash) |  |
| delete_message(id) |  |
| fetch_calendar(calendar_id) |  |
| delete_calendar(calendar_id) |  |
| clear_calendar(calendar_id) |  |
| list_appointments(calendar_id) |  |
| list_appointment_instances(calendar_id, appointment_id) |  |
| create_appointment(calendar_id, appointment) |  |
| импортировать_встречу(календарь_id, встреча) |  |
| получить_встречу(календарь_id, встреча_id) |  |
| обновить_встречу(календарь_id, встреча) |  |
| удалить_встречу(календарь_id, встреча_id) |  |
| создать_право_доступа(календарь_id, роль) |  |
| обновить_право_доступа(календарь_id, роль) |  |
| получить_право_доступа(календарь_id, роль_id) |  |
| удалить_право_доступа(календарь_id, роль_id) |  |
| список_прав_доступа(календарь_id) |  |
| получить_настройку(настройка) |  |
| получить_информацию_о_занятости(запрос) |  |
| получить_цвета() |  |
| получить_все_группы() |  |
| получить_контакты_из_группы(группа_id) |  |
| получить_все_контакты() |  |
| обновить_контакт(contact) |  |
| удалить_контакт(контакт_uri) |  |
| удалить_фото_контакта(фото_контакта) |  |
| обновить_фото_контакта(фото_контакта) |  |
| создать_фото_контакта(контакт, данные_изображения) |  |
| list_messages() |  |
| получить_сообщение(id) |  |
| отправить_сообщение(сообщение) |  |
| список_фильтров() |  |
| создать_фильтр(фильтр) |  |
| удалить_фильтр(id) |  |
| получить_фильтр(id) |  |
| refresh_token() |  |

### См. также

* namespace [aspose.email.clients.google](/email/python-net/aspose.email.clients.google/)
* assembly [Aspose.Email](/email/python-net/)

