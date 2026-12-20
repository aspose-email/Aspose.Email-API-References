---
title: "MailMessage"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 470
url: /ru/python-net/aspose.email/mailmessage/
---

## MailMessage class



Тип MailMessage раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| MailMessage(from_address, to) | Инициализирует новый экземпляр класса MailMessage. |
| MailMessage() | Инициализирует новый экземпляр класса [MailMessage](/email/python-net/aspose.email/mailmessage/) |
| MailMessage(from_address, to, subject, body) | Инициализирует новый экземпляр класса MailMessage. |
| MailMessage(from_address, to) | Инициализирует новый экземпляр класса MailMessage. |
## Свойства
| Имя | Описание |
| :- | :- |
| преамбула | Получает или задает текст преамбулы.<br/>            Он находится перед первой границей<br/>            и обычно включает пояснительную заметку для читателей, не поддерживающих MIME. |
| эпилог | Получает или задает текст эпилога.<br/>            Он находится после последней границы. |
| preferred_text_encoding | Получает или задает предпочтительную кодировку для всех текстовых свойств |
| from_address | Получает или задает адрес отправителя |
| отправитель | Получает или задает адрес отправителя |
| reverse_path | Получает или задает адрес ReversePath |
| reply_to_list | Получает или задает список адресов <br/>            для ответа в почтовом сообщении |
| to | Получает или задает коллекцию адресов, содержащую <br/>            получателей сообщения |
| bcc | Получает или задает коллекцию адресов <br/>            содержащую получателей BCC сообщения |
| cc | Получает или задает коллекцию адресов <br/> содержащую получателей копии (CC) |
| priority | Получает или задает приоритет сообщения |
| sensitivity | Получает или задает чувствительность сообщения |
| delivery_notification_options | Получает или задает уведомления о доставке |
| тема | Получает или задает строку темы |
| time_zone_offset | Получает или задает всемирное координированное время (UTC) <br/> смещение для дат сообщений.<br/> Это свойство определяет разницу часовых поясов, <br/> между локальным временем и UTC. |
| дата | Получает или задает дату сообщения |
| message_id | Получает или задает идентификатор сообщения |
| x_mailer | Получает или задает X-Mailer — программное обеспечение <br/> которое создало электронное сообщение |
| subject_encoding | Получает или задает кодировку темы |
| headers | Получает коллекцию заголовков сообщения |
| html_body | Получает или задает html-тело |
| body | Получает или задает представление тела сообщения в виде обычного текста.<br/> Если часть text/plain присутствует в сообщении, свойство возвращает её текстовые данные.<br/> В противном случае свойство возвращает текстовое содержимое свойства HtmlBody без html-разметки. |
| body_encoding | Получает или задает кодировку тела |
| is_body_html | Получает или задает значение, указывающее <br/> является ли тело сообщения в формате Html |
| is_signed | Получает значение, указывающее, подписано ли сообщение. |
| is_encrypted | Возвращает значение, указывающее, зашифровано ли сообщение. |
| is_read_only | Возвращает значение, указывающее <br/>            является ли сообщение только для чтения |
| item_id | Представляет идентификационную информацию о сообщении в почтовом ящике. |
| is_draft | Получает или задает значение, указывающее, было ли сообщение отправлено. |
| attachments | Получает коллекцию вложений сообщения |
| linked_resources | Получает коллекцию связанных ресурсов сообщения |
| alternate_views | Получает коллекцию альтернативных представлений сообщения |
| body_type | Получает тип тела. |
| original_is_tnef | Возвращает значение, указывающее <br/>            находится ли оригинальное сообщение EML в формате TNEF. |
| read_receipt_to | Получает или задает адрес уведомления о прочтении. |
## Методы
| Имя | Описание |
| :- | :- |
| load(file_name) |  |
| load(stream) |  |
| load(file_name, options) |  |
| load(stream, options) |  |
| validate_message(file_name) |  |
| validate_message(stream) |  |
| save(file_name) |  |
| save(file_name, options) |  |
| save(stream, options) |  |
| save(stream) |  |
| attach_signature(certificate, detached) |  |
| attach_signature(certificate) |  |
| check_signature(file_name) |  |
| check_signature(stream) |  |
| check_signature() |  |
| decrypt() |  |
| decrypt(certificate) |  |
| encrypt(certificate) |  |
| encrypt(certificates) |  |
| get_alternate_view_content(media_type) |  |
| import_from_stream(stream) |  |
| clone() |  |
| recompose_tnef_content() |  |
| set_html_body(value, detect_encoding) |  |
| get_html_body_text(show_url) |  |
| create_read_receipt(from_address, body_text) |  |
| add_alternate_view(view) |  |
| add_attachment(attachment) |  |
| remove_signature() |  |
| check_bounced() |  |

### См. также

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

