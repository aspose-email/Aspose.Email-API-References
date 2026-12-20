---
title: "MapiCalendar"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 140
url: /ru/python-net/aspose.email.mapi/mapicalendar/
---

## MapiCalendar class

Представляет элемент календаря MAPI.

Тип MapiCalendar раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MapiCalendar() | Инициализирует новый экземпляр класса [MapiCalendar](/email/python-net/aspose.email.mapi/mapicalendar/) |
| MapiCalendar(location, summary, description, start_date, end_date) | Инициализирует новый экземпляр класса MapiCalendar |
| MapiCalendar(location, summary, description, start_date, end_date, organizer, attendees) | Инициализирует новый экземпляр класса MapiCalendar |
| MapiCalendar(location, summary, description, start_date, end_date, organizer, attendees) | Инициализирует новый экземпляр класса MapiCalendar |
## Свойства
| Имя | Описание |
| :- | :- |
| свойства |  |
| code_page |  |
| item_id | Идентификатор элемента, используется с сервером. |
| attachments | Получает коллекцию вложений. |
| property_stream | Получает поток свойства. |
| named_properties | Получает именованные свойства сообщения. |
| recipients | Получает получателей сообщения. |
| sub_storages | Получает подхранилища. |
| named_property_mapping | Получает сопоставление именованных свойств. |
| subject_prefix | Получает префикс темы, который обычно указывает на действие с сообщением, например "FW: " для пересылки. |
| body_type | Получает тип тела. |
| body_rtf | Получает или задает текст сообщения в формате RTF. |
| body_html | Получает [body_rtf](/email/python-net/aspose.email.mapi/mapimessageitembase/) сообщения, преобразованного в HTML, если он присутствует, иначе пустую строку. |
| companies | Содержит названия компаний, связанных с элементом. |
| categories | Содержит ключевые слова или категории для объекта сообщения. |
| mileage | Содержит информацию о пробеге, связанную с элементом. |
| billing | Содержит информацию о выставлении счетов, связанную с элементом. |
| sensitivity | Получает чувствительность. |
| message_class | Получает чувствительную к регистру строку, идентифицирующую определённый отправителем класс сообщения, например IPM.Note.<br/>            Класс сообщения указывает тип, назначение или содержание сообщения. |
| supported_type | Получает поддерживаемый тип элемента. |
| body | Получает текст сообщения. |
| тема | Получает или задаёт тему сообщения. |
| организатор | Получает или задает организатора. |
| reminder_delta | Получает или задает интервал в минутах между временем, когда напоминание впервые становится просроченным, и временем начала объекта Calendar |
| reminder_set | Получает или задает значение, указывающее, установлено ли напоминание для объекта |
| reminder_file_parameter | Указывает полный путь к звуку, который клиент SHOULD воспроизводить, когда напоминание просрочено. |
| appointment_counter_proposal | Получает или задает значение, указывающее, является ли объект Meeting Response контрпредложением. |
| client_intent | Получает или задает действия, которые пользователь предпринял над этим объектом Meeting. |
| start_date_time_zone | Получает или задает информацию о часовом поясе, указывающую часовой пояс свойства StartDate |
| end_date_time_zone | Получает или задает информацию о часовом поясе, указывающую часовой пояс свойства EndDate |
| участники | Получает или задает участников |
| recurrence | Получает или задает свойства повторения |
| is_all_day | Получает или задает значение, указывающее, является ли событие целодневным |
| key_words | Получает или задает категории объекта календаря |
| start_date | Получает или задает дату и время начала события.<br/>            Если дата не задана, возвращается значение по умолчанию для datetime. |
| end_date | Получает или задает дату и время окончания события.<br/>            Если дата не задана, возвращается значение по умолчанию для datetime. |
| sequence | Получает или задает номер последовательности |
| busy_status | Получает или задает статус занятости |
| location | Получает или задает место события |
| uid | Получает уникальный идентификатор |
## Методы
| Имя | Описание |
| :- | :- |
| set_property(pd, value) |  |
| set_property(value) |  |
| try_get_property_string(tag, codepage) |  |
| try_get_property_string(tag) |  |
| try_get_property_string(tag, value, codepage) |  |
| try_get_property_string(tag, value) |  |
| get_property_string(tag, codepage) |  |
| get_property_string(tag) |  |
| set_body_content(content, content_type) |  |
| set_body_content(content, content_type, compression) |  |
| save(file_path, save_options) |  |
| save(stream, save_options) |  |
| save(file_path) |  |
| save(file_path, save_format) |  |
| save(stream) |  |
| save(stream, save_format) |  |
| get_property(pd) |  |
| try_get_property_data(tag) |  |
| get_property_bytes(tag) |  |
| get_property_int32(tag) |  |
| get_property_long(tag) |  |
| get_property_short(tag) |  |
| get_property_boolean(tag) |  |
| get_property_date_time(key) |  |
| is_store_unicode_ok() |  |
| try_get_property_date_time(tag, value) |  |
| try_get_property_long(tag, value) |  |
| try_get_property_int32(tag, value) |  |
| set_body_rtf(content, compression) |  |
| set_message_flags(flags) |  |
| remove_property(tag) |  |
| get_underlying_message() |  |

### См. также

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

