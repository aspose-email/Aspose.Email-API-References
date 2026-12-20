---
title: "Appointment"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 10
url: /ru/python-net/aspose.email.calendar/appointment/
---

## Appointment class

Представляет календарь в электронном письме.

Тип Appointment раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| Appointment(location, start_date, end_date, organizer, attendees) | Инициализирует новый экземпляр класса Appointment |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees) | Инициализирует новый экземпляр класса Appointment |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees, uid) | Инициализирует новый экземпляр класса Appointment |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees, recurrence_pattern) | Инициализирует новый экземпляр класса Appointment |
| Appointment(location, summary, description, start_date, end_date, organizer, attendees, uid, recurrence_pattern) | Инициализирует новый экземпляр класса Appointment |
## Свойства
| Имя | Описание |
| :- | :- |
| location | Получает или задает location. |
| microsoft_importance | Указывает важность встречи. |
| microsoft_busy_status | Указывает статус ЗАНЯТО для встречи. |
| microsoft_intended_status | Указывает статус INTENDED встречи. |
| transparency | Указывает, должна ли эта встреча быть видимой в поиске доступности. |
| status | Получает или задает общий статус или подтверждение объекта. |
| summary | Получает или задает summary. |
| description | Получает или задает description. |
| html_description | Получает или задает HTML-представление description. |
| is_description_html | Получает или задает значение, указывающее, находится ли описание в формате HTML |
| start_date | Получает или задает дату начала. |
| end_date | Получает или задает дату окончания. |
| date_time_stamp | Получает или задает дату/время создания экземпляра объекта iCalendar.. |
| created_date | Получает или задает дату и время создания календарной информации. |
| last_modified_date | Получает или задает дату и время последнего изменения календарной информации. |
| участники | Получает или задает участников. |
| optional_attendees | Получает необязательных участников. |
| организатор | Получает или задает организатора. |
| recurrence | Получает или задает шаблон повторения. |
| sequence_id | Получает идентификатор последовательности. |
| version | Получает версию файла ICS/VCS. |
| flags | Получает или задает флаги встречи. |
| method_type | Получает или задает тип метода объекта iCalendar, связанный <br/>            с объектом календаря. |
| reminders | Содержит коллекцию объектов AppointmentReminder [AppointmentReminder](/email/python-net/aspose.email.calendar/appointmentreminder/). |
| attachments | Получает коллекцию вложений встречи. |
| start_time_zone | Часовой пояс начала |
| end_time_zone | Часовой пояс окончания |
| unique_id | Получает или задает строковое значение, содержащее GUID элемента календаря.<br/>            В MS Exchange это свойство mapi PidLidGlobalObjectId. |
## Методы
| Имя | Описание |
| :- | :- |
| request_apointment() |  |
| request_apointment(seq_id) |  |
| cancel_appointment() |  |
| cancel_appointment(seq_id) |  |
| update_appointment() |  |
| update_appointment(seq_id) |  |
| to_mail_message(action, seq_id) |  |
| to_mail_message(action) |  |
| to_mail_message() |  |
| get_appointment_text() |  |
| get_appointment_text(formatting_options) |  |
| save(file_path) |  |
| save(file_path, save_format) |  |
| save(file_path, save_options) |  |
| save(stream) |  |
| save(stream, save_format) |  |
| save(stream, save_options) |  |
| load(file_path) | Загружает [Appointment](/email/python-net/aspose.email.calendar/appointment/) из файла.<br/>            Поддерживаемые форматы файлов: iCalendar |
| load(file_path, options) | Загружает [Appointment](/email/python-net/aspose.email.calendar/appointment/) из файла.<br/>            Поддерживаемые форматы файлов: iCalendar |
| load(stream) | Загружает [Appointment](/email/python-net/aspose.email.calendar/appointment/) из файла.<br/>            Поддерживаемые форматы файлов: iCalendar |
| load(stream, apply_local_time_zone) | Загружает [Appointment](/email/python-net/aspose.email.calendar/appointment/) из файла.<br/>            Поддерживаемые форматы файлов: iCalendar |
| load(stream, options) | Загружает [Appointment](/email/python-net/aspose.email.calendar/appointment/) из файла.<br/>            Поддерживаемые форматы файлов: iCalendar |
| reset_time_zone() |  |
| set_time_zone(tz_name) |  |
| to_mapi_message() |  |
| get_appointment_html() |  |

### См. также

* namespace [aspose.email.calendar](/email/python-net/aspose.email.calendar/)
* assembly [Aspose.Email](/email/python-net/)

