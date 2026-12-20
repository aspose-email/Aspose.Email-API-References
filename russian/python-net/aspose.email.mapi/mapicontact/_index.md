---
title: "MapiContact"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 330
url: /ru/python-net/aspose.email.mapi/mapicontact/
---

## MapiContact class

Представляет элемент контакта MAPI.

Тип MapiContact раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MapiContact() | Инициализирует новый экземпляр класса [MapiContact](/email/python-net/aspose.email.mapi/mapicontact/) |
| MapiContact(display_name, electonic_address) | Инициализирует новый экземпляр класса MapiContact |
| MapiContact(display_name, electonic_address, company_name) | Инициализирует новый экземпляр класса MapiContact |
| MapiContact(display_name, electonic_address, company_name, primary_telephone_number) | Инициализирует новый экземпляр класса MapiContact |
## Свойства
| Имя | Описание |
| :- | :- |
| свойства |  |
| code_page |  |
| item_id | Идентификатор элемента, используется с сервером. |
| attachments | Получает вложения контакта. |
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
| name_info | Свойства используются для указания имени <br/> лица, представленного контактом |
| personal_info | Укажите другую дополнительную информацию о контакте |
| professional_info | Свойства используются для хранения профессиональных <br/> деталей о лице, представленном контактом |
| telephones | Укажите телефонные номера <br/>            для контакта |
| electronic_addresses | Укажите свойства для до трёх разных <br/>            адресов электронной почты  <br/>            и трёх разных факсовых адресов |
| physical_addresses | Укажите три физических адреса: <br/> Home Address, Work Address и Other Address.<br/> Один из адресов может быть помечен как почтовый адрес |
| events | Укажите события, связанные с контактом |
| other_fields | Укажите другие поля контакта. |
| photo | Содержит фото контакта[MapiContactPhoto](/email/python-net/aspose.email.mapi/mapicontactphoto/). |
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
| from_v_card(file_path) |  |
| from_v_card(file_path, encoding) |  |
| from_v_card(stream) |  |
| from_v_card(stream, encoding) |  |
| save(file_path) |  |
| save(file_path, save_format) |  |
| save(file_path, save_options) |  |
| save(stream) |  |
| save(stream, save_format) |  |
| save(stream, save_options) |  |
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

