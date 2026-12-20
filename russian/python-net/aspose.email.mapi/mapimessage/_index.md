---
title: "MapiMessage"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 560
url: /ru/python-net/aspose.email.mapi/mapimessage/
---

## MapiMessage class

Представляет документ формата Outlook Message, который можно разобрать.

Тип MapiMessage раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MapiMessage() | Инициализирует новый экземпляр класса [MapiMessage](/email/python-net/aspose.email.mapi/mapimessage/)  |
| MapiMessage(format) | Инициализирует новый экземпляр класса MapiMessage |
| MapiMessage(from_address, to, subject, body, format) | Инициализирует новый экземпляр класса MapiMessage |
| MapiMessage(from_address, to, subject, body) | Инициализирует новый экземпляр класса MapiMessage |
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
| is_signed | Получает значение, указывающее, подписано ли сообщение. |
| is_encrypted | Возвращает значение, указывающее, зашифровано ли сообщение. |
| reply_to | Получает или задает имена получателей ответа. |
| normalized_subject | Получает нормализованную тему сообщения. |
| display_to | Получает список отображаемых имен основных (To) получателей сообщения, разделённых точками с запятой (;). |
| display_name_prefix | Получает префикс отображаемого имени. |
| display_name | Получает отображаемое имя сообщения. |
| display_cc | Получает список отображаемых имен всех получателей копии (CC) сообщения, разделённых точками с запятой (;). |
| display_bcc | Возвращает список отображаемых имён всех получателей скрытой копии (BCC) сообщений, разделённых точками с запятой (;). |
| sender_email_address | Получает или задаёт адрес электронной почты отправителя сообщения. |
| sender_smtp_address | Получает или задаёт адрес электронной почты отправителя сообщения. |
| sender_address_type | Получает тип адреса электронной почты отправителя сообщения. |
| sender_name | Получает или задаёт отображаемое имя отправителя сообщения. |
| transport_message_headers | Получает информацию о конверте сообщения, специфичную для транспортного уровня. |
| internet_message_id | Получает идентификатор сообщения. |
| conversation_topic | Получает тему первого сообщения в цепочке разговора. |
| sent_representing_email_address | Получает или задаёт адрес электронной почты пользователя, представляемого отправителем. |
| sent_representing_smtp_address | Получает или задаёт адрес электронной почты пользователя, представляемого отправителем. |
| sent_representing_address_type | Получает тип адреса для пользователя, представляемого отправителем. |
| sent_representing_name | Получает или задаёт отображаемое имя пользователя, представляемого отправителем. |
| client_submit_time | Получает или задаёт дату и время <br/>            когда отправитель сообщения отправил сообщение. |
| delivery_time | Получает или задаёт дату и время <br/>            когда сообщение было доставлено. |
| headers | Получает заголовки транспортного сообщения |
| flags | Получает флаги сообщения. |
| read_receipt_requested | Получает или задает значение, указывающее, запрашивается ли подтверждение о прочтении. |
| message_format | Получает формат сообщения Outlook. |
| is_template | Определяет, является ли сообщение шаблоном Outlook (.oft). |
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
| decrypt() |  |
| decrypt(certificate) |  |
| load(file_name) |  |
| load(stream) |  |
| load(stream, options) |  |
| load(file_name, options) |  |
| from_mail_message(file_name) |  |
| from_mail_message(stream) |  |
| from_mail_message(message) |  |
| from_mail_message(message, options) |  |
| load_from_tnef(stream) |  |
| load_from_tnef(file_name) |  |
| is_msg_format(file_name) |  |
| is_msg_format(stream) |  |
| add_custom_property(property, string_name_id) |  |
| add_custom_property(type, data, string_name_id) |  |
| save(file_name, options) |  |
| save(stream, options) |  |
| save(file_name) |  |
| save(stream) |  |
| save_as_tnef(stream) |  |
| save_as_tnef(file_name) |  |
| save_as_template(file_name) |  |
| save_as_template(stream) |  |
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
| remove_signature() |  |
| check_signature() |  |
| from_properties(properties) |  |
| remove_attachments(path) |  |
| destroy_attachments(path) |  |
| set_string_property_value(tag, value) |  |
| get_custom_properties() |  |
| to_mapi_message_item() |  |
| to_mail_message(options) |  |
| check_bounced() |  |
| clone() |  |

### См. также

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

