---
title: "MapiNote"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 630
url: /ru/python-net/aspose.email.mapi/mapinote/
---

## MapiNote class

Представляет элемент заметки MAPI ("липкая заметка").

Тип MapiNote раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MapiNote() | Инициализирует новый экземпляр класса [MapiNote](/email/python-net/aspose.email.mapi/mapinote/). |
| MapiNote(subject, body) | Инициализирует новый экземпляр класса MapiNote |
## Свойства
| Имя | Описание |
| :- | :- |
| свойства |  |
| code_page |  |
| item_id | Идентификатор элемента, используется с сервером. |
| attachments | Получает вложения в сообщении. |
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
| creation_date | Получает или задает дату создания заметки |
| цвет | Получает или задает предлагаемый цвет фона объекта Note |
| width | Получает или задает ширину видимого окна сообщения в пикселях |
| height | Получает или задает высоту видимого окна сообщения в пикселях |
| x_position | Получает или задает расстояние в пикселях, <br/>            от левого края экрана <br/>            которое пользовательский интерфейс отображает объект Note |
| y_position | Получает или задает расстояние в пикселях, <br/>            от верхнего края экрана <br/>            которое пользовательский интерфейс отображает объект Note |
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
| save(stream, save_format) |  |
| save(file_path, save_format) |  |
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

