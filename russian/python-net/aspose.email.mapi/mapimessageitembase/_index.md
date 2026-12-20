---
title: "MapiMessageItemBase"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 570
url: /ru/python-net/aspose.email.mapi/mapimessageitembase/
---

## MapiMessageItemBase class

Представляет базовый класс для всех классов MapiMessageItem и содержит общие коллекции свойств mapi, вложений, получателей.

Тип MapiMessageItemBase раскрывает следующие члены:
## Свойства
| Имя | Описание |
| :- | :- |
| свойства | Получает коллекцию свойств. |
| code_page | Получает кодовую страницу. |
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

### См. также

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

