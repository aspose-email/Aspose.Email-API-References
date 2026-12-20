---
title: "Attachment"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 130
url: /ru/python-net/aspose.email/attachment/
---

## Attachment class

Представляет вложение электронной почты.

Тип Attachment раскрывает следующие члены:
## Конструкторы
| Имя | Описание |
| :- | :- |
| Attachment(file_name) | Инициализирует новый экземпляр класса Attachment |
| Attachment(file_name, media_type) | Инициализирует новый экземпляр класса Attachment |
| Attachment(file_name, content_type) | Инициализирует новый экземпляр класса Attachment |
| Attachment(content_stream, name) | Инициализирует новый экземпляр класса Attachment |
| Attachment(content_stream, name, media_type) | Инициализирует новый экземпляр класса Attachment |
| Attachment(content_stream, content_type) | Инициализирует новый экземпляр класса Attachment |
## Свойства
| Имя | Описание |
| :- | :- |
| content_stream | Получает или задает поток содержимого. |
| content_id | Получает или задает идентификатор содержимого. |
| headers | Получает коллекцию заголовков вложения. |
| content_type | Получает или задает тип содержимого. |
| transfer_encoding | Получает или задает кодировку передачи. |
| is_tnef | Возвращает значение, указывающее, является ли вложение сообщением в формате TNEF. |
| is_embedded_message | Возвращает значение, указывающее, является ли вложение вложенным сообщением. |
| name | Получает или задает имя вложения |
| name_encoding | Получает или задает кодировку имени вложения |
| content_disposition | Получает заголовок Content-Disposition |
| is_uri | Получает значение, указывающее, является ли вложение URI-вложением. |
| preferred_text_encoding | Получает или задает предпочтительную текстовую кодировку |
## Методы
| Имя | Описание |
| :- | :- |
| save(stream) |  |
| save(file_name) |  |
| create_attachment_from_string(content, name) |  |
| create_attachment_from_string(content, name, content_encoding, media_type) |  |
| create_attachment_from_string(content, content_type) |  |

### См. также

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

