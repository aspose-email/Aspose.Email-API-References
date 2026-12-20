---
title: "MapiTask"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 730
url: /ru/python-net/aspose.email.mapi/mapitask/
---

## MapiTask class

Представляет элемент задачи MAPI.

Тип MapiTask раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MapiTask() | Инициализирует новый экземпляр класса [MapiTask](/email/python-net/aspose.email.mapi/mapitask/). |
| MapiTask(subject, body, start_date, due_date) | Инициализирует новый экземпляр класса MapiTask |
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
| percent_complete | Получает или задаёт прогресс, достигнутый пользователем в задаче. |
| actual_effort | Получает или задаёт количество минут, которое <br/>            пользователь фактически потратил на работу над задачей. |
| estimated_effort | Получает или задаёт количество минут <br/>            которое пользователь планирует потратить на работу над задачей. |
| due_date | Получает или задаёт дату, к которой пользователь ожидает завершения работы <br/>            над задачей. |
| start_date | Получает или задаёт дату, когда пользователь <br/>            ожидает начала работы над задачей. |
| date_completed | Получает или задаёт дату, когда <br/>            пользователь завершил работу над задачей. |
| last_update | Получает или задаёт дату и время самого <br/>            последнего изменения, внесённого в объект Task. |
| recurrence | Получает или задаёт свойства повторения. |
| history | Получает или задаёт тип изменения <br/>            которое было последним внесено в объект Task. |
| users | Получает или задаёт информацию о пользователях задачи. |
| status | Получает или задаёт статус прогресса пользователя в задаче. |
| mode | Получает или задаёт статус назначения объекта Task. |
| состояние | Получает или задаёт текущее состояние назначения <br/>            объекта Task. |
| priority | Получает или задаёт текущий приоритет объекта Task. |
| acceptance_state | Получает или задает состояние принятия задачи. |
| flags | Получает флаги индикации объекта Task. |
| reminder_time | Получает или задает начальное время сигнала для напоминания |
| reminder_set | Получает или задает значение, указывающее, установлено ли напоминание для объекта |
| reminder_file_parameter | Указывает полный путь к звуку, который клиент SHOULD воспроизводить, когда напоминание просрочено. |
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
| from_v_todo(file_path) |  |
| from_v_todo(file_path, detect_encoding) |  |
| from_v_todo(stream) |  |
| from_v_todo(stream, detect_encoding) |  |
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

